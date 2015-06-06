#### What's the matching phase

This phase is about matching the sift points we have found and thus find links between images.

**The trivial algorithm :**

The *trivial* algorithm begins by taking each pairs of images and read their sift points files. After that, the algorithm searches for the *nearest* neighbor in the second image of each point in the first image. The nearest neighbor is find in the sift's descriptor 128 dimensional space. Using a function that will minimize the euclidean distance between the two keypoints, it's *easy* to find the right neighbor. Problem is this algorithm always finds a nearest neighbor, but sometimes the nearest neighbor is far and the result is not accurate.

**The algorithm used :**

The algorithm used computed the matches on each pairs in one direction only. For instance, It means that the pair 0-1 is computed, but not 1-0. It uses the <a href=http://www.cs.ubc.ca/research/flann/>FLANN</a> implemented by openCV. The FLANN constructs a k-d tree to divide the 128 space in different zones. The search is then much more efficient. The key to eliminate most of bad matches is to find the two nearest instead and calculate the distance ratio between both. If the ratio exceed 0.6, the match is pruned. David Lowe suggest a ratio of 0.8 in his 2004 paper <a href=http://www.cs.ubc.ca/~lowe/papers/ijcv04.pdf>*Distinctive image features from scale-invariant keypoints*</a>, but other softwares like BundlerSFM use 0.6 and it shows great results. For compatibility purpose, it's been chosen to use 0.6.

#### How do I match the sift points in my code?

Only few lines of code are needed to find the nearest neighbor thanks to openCV :

```c
FlannBasedMatcher matcher(makePtr<flann::KDTreeIndexParams>(), makePtr<flann::SearchParams>(64));

vector<vector<DMatch> > two_matches;

matcher.knnMatch(img2.des, img1.des, two_matches, 2);

//Loop to prune bad matches
for(int i = 0; i < img2.des.rows; i++)
{
	if(two_matches[i][0].distance < 0.6 * two_matches[i][1].distance)
	{
		container.NM++;
		container.matches.push_back(two_matches[i][0]);
	}
}
```

#### What's parallel?

I choose to distribute pairs over my worker cores using this distribution :

```c
/*
 id => id of the core
 size => number of cores
 dir => working directory infos
 start => starting index
 ending => ending index
*/

int numimages = dir.getNBImages();


numimages = numimages * (numimages - 1) / 2;

int distFactor = numimages / size;
int distError = numimages % size;

if (id < distError)
	*start = id * (distFactor + 1);
	*end = (id + 1) * (distFactor + 1);
else
	*start = id * distFactor + distError;
	*end = *start + distFactor;

```

When each core computes its distribution, it starts a double loop. The distribution tells it where to start and where to stop. To eliminate the communication during computation, the writing is done only at the end. Each core waits its turn to write in the file containing all the match. Core 0 begins and then send a message to the next core that he just freed the file. It goes like this until last core write in the file.

#### What's the format of output files?

There's one file all the match information. The format is the same BundlerSFM uses :

**First pair :**

*2 int for images index*</br>
[ image 1 ] [ image 2 ]\n

*1 int for number of matches*
[ x ]

*x match descriptors*</br>
[ keypoint index image 1 ] [ keypoint index image 2 ]\n</br>
[ '' ] [ '' ]\n</br>
[ '' ] [ '' ]\n</br>
...

**Second pair :**

*Same format than first pair*

**etc...**
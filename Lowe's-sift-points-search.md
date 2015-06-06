Lowe's sift points search
-------------------------

#### What's a sift point?

On a given image, a Scale-invariant feature transform (sift) is a point of interest with characteristics that will be mostly identical in another image that consists of the geometric transformation of the first.

You can learn more on Lowe's sift points on this <a href=http://www.scholarpedia.org/article/Scale_Invariant_Feature_Transform>website</a> and on its wikipedia <a href=http://fr.wikipedia.org/wiki/Scale-invariant_feature_transform>page</a>. Here's the <a href=http://www.cs.ubc.ca/~lowe/keypoints/>website</a> of the Lowe's keypoints detector.

#### How do I detect the sift points in my code?

With openCV 3.0, it's pretty easy to detect sift point on an image. In fact, it takes me three lines of code. I create the detector with this <a href=google.com>line</a> :

```c
Ptr<SIFT> ptrSIFT = SIFT::create();
```

and I detect those points thanks to those <a href=google.com>lines</a> :

```c
ptrSIFT->detect(img, keypoints);

ptrSIFT->compute(img, keypoints, des);
```

#### What's parallel?

I had to isolate a part of the algorithm and distribute it to the worker cores. I choose to distribute the detection of sift points, because it's already an independent task. Each core begin to compute its starting index and ending index in preparation to execute a single loop, where an index represents an image to compute. Here's the algorithm I use to compute the right indexes :

```c
/*
 id => id of the core
 size => number of cores
 dir => working directory infos
 start => starting index
 ending => ending index
*/

int numimages = dir.getNBImages();

int distFactor = numimages / size;
int distError = numimages % size;

if (id < distError)
	*start = id * (distFactor + 1);
	*end = (id + 1) * (distFactor + 1);

else
	*start = id * distFactor + distError;
	*end = *start + distFactor;

```

Each working core are used to write in the files, since there's a file output for each image describing its sift points.

#### What's the format of output files?

There's one file for each computed images. The format is the Lowe's format, that is:  

**File Header :**

*2 int*</br>
[ Number of points ] [ Descriptor size ]\n

**First point :**

*4 float for point header*</br>
[ y coordinate ] [ x coordinate ] [ scale ] [ angle in rad ]\n

*128 int with this disposition for descriptor*</br>
[ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ]\n</br>
[ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ]\n</br>
[ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ]\n</br>
[ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ]\n</br>
[ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ]\n</br>
[ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ]\n</br>
[ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ]\n</br>
[ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ] [ ]\n

**Second point :**

*Same format than first point*

**etc...**

Note that I use size instead of scale in my files, because openCV does not give scale. It does not change anything for structure from motion, but it might change something if you use my sift points files for something else.
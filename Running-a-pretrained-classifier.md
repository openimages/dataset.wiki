In order to run the pretrained Inception v3 classifier, the following steps are required:

1. [Install TensorFlow](https://www.tensorflow.org/versions/r0.11/get_started/os_setup.html) and make sure Python knows how to find it (for example, if [Virtualenv](https://www.tensorflow.org/versions/r0.11/get_started/os_setup.html#virtualenv-installation) is used, the terminal session needs to be activated with it.

2. Download the checkpoint:

```
$ tools/download_data.sh
...
2016-11-02 14:47:06 (46.5 MB/s) - ‘model_2016_08.tar.gz’ saved [595645095/595645095]
```

3. (optional) Download a cat image.

```
$ wget -O /tmp/cat.jpg https://farm6.staticflickr.com/5470/9372235876_d7d69f1790_b.jpg
```

4. Run the inference script on an image:

```
$ tools/classify.py /tmp/cat.jpg 
5723: /m/0jbk - animal (score = 0.94)
3473: /m/04rky - mammal (score = 0.93)
4605: /m/09686 - vertebrate (score = 0.90)
1261: /m/01yrx - cat (score = 0.89)
3981: /m/068hy - pet (score = 0.86)
841: /m/01l7qd - whiskers (score = 0.81)
2430: /m/0307l - cat-like mammal (score = 0.76)
4349: /m/07k6w8 - small to medium-sized cats (score = 0.72)
2537: /m/035qhg - fauna (score = 0.46)
1776: /m/02cqfm - close-up (score = 0.42)
```

More options are available, see [classify.py](https://github.com/openimages/dataset/blob/master/tools/classify.py).
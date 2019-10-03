# Using Lepton 3.x on Raspberry PI (en)

# Introduction
- I wanted to know how to measure temperature easily.
- It's possible by combining Raspberry PI and FLiR Lepton. ( it's affordable. )
- There are some examples. I thought it was easy.

**But it is not easy way.**

# Specification about Lepton
- There are 2 series of Lepton. ( 2.x /  3.x )
- The big difference is the number of pixels.
  - Lepton 2.x : 80x60 (4800) pixels.
  - Lepton 3.x : 160x120 (19200) pixels. 
  - Actual image![lepton2.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/427107/1f24de30-74ca-d20d-be95-bb3f39f8d9b7.png)
![lepton3.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/427107/717d75a2-af4d-e5e0-8d1e-2811e46f908b.png)
  - Even expensive, Lepton 3.x is more attractive than 2.x
- Breakout Board support Lepton 2.x and 3.x.
  - https://ctl-commerce.com/item/250_0587_00.html
- I found a bad explanation on the link.
  - FLIR reports that combining Breakout Board and Lepton 3.x have some problems ......

## Inquiry result

~~~
FLIR reports that combining Lepton 3.0/3.5 and Breakout Board have some problems.
Basically, if you keep SPI bus cycle for Lepton 3.x, there is no problem.
In multitasking OS such as Linux, scheduling and other problems may occur.
It's not a hardware issue with Lepton 3.x or Breakout Board.
You must be handled by software.

FLIR recommends that Lepton 3.x be combined with PureThermal2.
There is no reference on the use of breakout boards.
Some examples are posted on the web, but basically you have to check the program and its execution results yourself.
~~~

## Purchase list

| Name         |Quantity|Remarks|
|--------------|--------|-------|
|Lepton 2.5    |  1 |I thought it works without problems (probably)|
|Lepton 3.5    |  1 |I didn't know that it works good or not.|
|Breakout Board|  2 ||
|cable         |  * ||
- Such an atmosphere.（Lepton 2 and 3 look same parts. This labeled '3'）
![raspberrypi3+lepton3.JPG](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/427107/12667050-6c33-6636-40ce-d289110af365.jpeg)


# Using Lepton 2.x
- The following article is very helpful. (but japanese text site.)
  - https://qiita.com/yyasuda/items/338abfe812806e8e9357

# Using Lepton 3.x
- PullRequest status on GitHub(groupgets/LeptonModule) is 'PENDING' .
  - https://github.com/groupgets/LeptonModule/pull/53
  - It's looks some problems there are.
  - And it's hard to understand about this commit for me.
- I read some documents and edited some source files about raspberrypi_video.
  - I forked from https://github.com/yyasuda/LeptonModule (This repository works without probrems.)
- Main editing points for Lepton 3.x
  - change pixels (80x60 --> 160x120)
  - get 'segment number'
  - recalcuration rows/cols
  - cahnge SPI bus speed
     - **IMPORTANT**
     - Data size increased 4 times. Then data transfer is not in time.
- Improve difficult-to-use features
  - Colored by fixed range.
     - Lepton 2.x diaplays image 
     - In the worst case, Lepton 3.x displays images colored in 4 ranges.
  - Selectable colormap
  - Display easy help messages

## Execution
- Movie
  - https://youtu.be/DWNsL8pUeFU

- Display help '-h'

~~~
$ ./raspberrypi_video -h
Usage: raspberrypi_video [OPTION]...
 -h      display this help and exit
 -cm x   select colormap
           1 : rainbow
           2 : grayscale
           3 : ironblack [default]
 -tl x   select type of Lepton
           2 : Lepton 2.x [default]
           3 : Lepton 3.x
               [for your reference] Please use nice command
                 e.g. sudo nice -n 0 ./raspberrypi_video -tl 3
 -ss x   SPI bus speed [MHz] (10 - 30)
           20 : 20MHz [default]
 -min x  override minimum value for scaling (0 - 65535)
           [default] automatic scaling range adjustment
           e.g. -min 30000
 -max x  override maximum value for scaling (0 - 65535)
           [default] automatic scaling range adjustment
           e.g. -max 32000
~~~

- It works mode 'Lepton 2.x' by no option.

~~~
$ sudo ./raspberrypi_video
~~~
- Using Lepton 3.x

~~~
$ sudo ./raspberrypi_video -tl 3
~~~

- Using Lepton 3.x and colored by rainbow

~~~
$ sudo ./raspberrypi_video -tl 3 -cm 1 -min 30000 -max 32000
~~~
Such an atmosphere![lepton3-rainbow.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/427107/0618cf03-84ac-7088-b1df-a6e36da5a36c.png)

- use 'nice' command as you like

~~~
$ sudo nice -n 0 ./raspberrypi_video -tl 3 -cm 1 -min 30000 -max 32000
~~~

- Using Lepton 3.x and colored by rainbow without min/max options

~~~
$ sudo ./raspberrypi_video -tl 3 -cm 1
~~~
Such an atmosphere![auto_scaling_range_adjustment.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/427107/a77f237c-9861-78ed-8dd4-1ba5252efe30.png)

## GitHub
- [CAUTION] Please see 'support_lepton3', not 'master'.
  - https://github.com/higuchi-toshio-intec/LeptonModule/tree/support_lepton3

# Appendix
## 2019/09/24
- I got a good suggestion.
  > the original automatic range adjustment feature is also convenient, especially for the first time user.
  - If there ware not automatic scaling range adjustment function, I could not reach this state.
  - **Never forget beginners's spirit**

## 2019/09/26
- I got a response "It's really not usable for me though." from [groupgets/LeptonModule](https://github.com/groupgets/LeptonModule/)
  - I have no Raspberry PI 4.
  - His rpi4 has a higher performance CPU than rpi3. I think it's unlikely to lose data.
  - I have no idea. sorry.
- I didn't describe about the execution environment. Please see following link.
  - https://github.com/higuchi-toshio-intec/LeptonModule/wiki/Environment
- I uploaded a video
  - It's not so good, but it's not so bad.
  - https://youtu.be/DWNsL8pUeFU


<!-- eof -->

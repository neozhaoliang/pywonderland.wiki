This program is motivated by pmneila's [javascript project](http://pmneila.github.io/jsexp/grayscott/).

## Usage

Firstly make sure `pyglet` is installed on your computer:

```bash
pip install pyglet
```

Then run `python main.py` to play with the simulation. You can specify more params by running

```bash
python main.py -width 600 -height 480 -p unstable -v 1 
```

which creates a window of size 600x480, running the pattern "unstable" and saving the frames to the folder `frames/`.

Mouse and keyboard control:

1. Click or drag your mouse to draw on the window.
2. Press `s` to switch to another pattern.
3. Press `p` to use another palette.
4. Press `Enter` to take snapshots.
5. Press `space` to clear the window.
6. Press `Ctrl + s` to save current config to the json file `palette.json`. 
7. Press `Ctrl + o` to load a config from `palette.json`.
8. Press `Ctrl + v` to start saving the frames into a folder and press `Ctrl + v` to stop saving frames.
9. Press `Esc` to exit.

## Snapthots

#### Unstable

![](img/grayscott/unstable.png)

#### Coral

![](img/grayscott/coral.png)

#### Bacteria

![](img/grayscott/bacteria.png)

#### Zebrafish

![](img/grayscott/zebrafish.png)


## About the code


To understand the code you must have some basic knowledge of the OpenGL rendering pipeline and the shading language. Beginners may start by learning how to draw a triangle on the screen with shader programs, and then move on to more advanced topics like framebuffers and projective transformations.

The core part of the code are the two shader files `reaction.frag` and `render.frag`. Here `reaction.frag` is used to compute the process in an invisible buffer and `render.frag` is used to display the result in the window buffer.

`pyglet.gl` is only a thin wrapper of OpenGL so one has to write his own helper classes to manage things like vao, vbo, framebuffer, etc. There are some modules like `vispy` and `gletools` that do this job, but that lays the burden of learning one more package.

I wrote two helper classes `shader.py` (adapted from other people's work) and `framebuffer.py`. They are not meant to be serious tools, just kept simple and suffice for our work.

The `glsl` code borrows heavily from pmneila's work, the most genius part in his code is the use of a `brush` variable (`u_mouse` in our program) as the interface between the shader and the mouse.

I found it hard to program buttons and menus in pyglet, so let this be a command line version.


## How to make video and gif animations

You may press `Ctrl + v` to start saving frames at any time, and press `Ctrl + v` again to stop this. Then you can do whatever you like with the frames:

to make a gif animation (assuming `ImageMagick` is installed), run the bash commmand

```bash
./makegif.sh
```

To make a mp4 animation (assuming `FFmpeg` is installed):

```bash
./makemp4.sh
```

For example to make the following gif, do

![](img/grayscott/grayscott.gif)

1. run 
   ```bash
   python main.py -width 200 -height 120 -p unstable -s 1 -v 1
   ```

2. let the animation run for a while and then press `Ctrl + v` to stop saving frames.

3. run `./makegif.sh` to create the gif file.

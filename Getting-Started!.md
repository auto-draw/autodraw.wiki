# Getting Started with AutoDraw

So, you'd like to start using AutoDraw.
Firstly, you'll need to get a copy of AutoDraw. You can download AutoDraw from any of the following official links:
* [GitHub Releases](https://github.com/auto-draw/autodraw/releases/latest)
* [Auto-Draw](https://auto-draw.com/download.php)

Beware that as of 2/6/2025, only Windows is currently officially supported. You are free however to try building the latest build of AutoDraw for your platform, by copying the source, and running the build script for your specified platform.
Both Linux and MacOS Support kind of work, but its not quite stable yet. (MacOS has Signing Issues, Linux has a vast amount of differing systems to account for)

Now that you've downloaded a copy of AutoDraw, you'll want to unzip the download, and then open autodraw.exe.

You'll be greeted with something like this.

![Guide](https://github.com/user-attachments/assets/a4b6e920-9dbe-4ba1-a9f4-4b91d3d038e9)

You'll want to start by pressing the Open Image button. This will open up a prompt for you to select your image.
You should see something like this:

![autodraw_jytoGGqkh3](https://github.com/user-attachments/assets/7bc5cc58-2643-4f2f-a8db-5cfc73864bff)

Now, you'll just want to press Process Image.

![autodraw_FEAD8c0hM5](https://github.com/user-attachments/assets/73b2d4f0-c407-4390-a0d0-99404c5e64bd)

Your image will now be in only Black and White. The Black Area is what will be drawn.
But oh no! I don't want to draw the sky as well! That's no problem! All we need to do is change the **Luminance Threshold**
Within settings, we can change the luminance threshold. Basically, anything above the maximum luminance, will be drawn. Here's a video to illustrate that:

https://github.com/user-attachments/assets/898280d9-8d31-4b42-b53b-b8782296575d

For this example, I'll use a Luminance Threshold of 0,45, so only the shrubbery is drawn. Keep in mind, this image isn't a great example, we recommend using line-art or sketch drawings instead, or anything with defined dark lines.

![Example](https://github.com/user-attachments/assets/8f32e2c9-694d-4626-bd0f-94e4d06c7032)

In the above image, there are a few dots, those may slow down the drawing, depending on the game you're in and your device, since we cant keep jumping between tiny dots, but I'll ignore them.

Now lets take a look at the Interval and Click Delay.
Interval, is the speed in which your image will be drawn. The higher the number is, the slower it will be.
*  This speed can be measured as: 1 Interval = 100 nanoseconds
*  Faster does not mean better. In some games, you will lose detail.

Click Delay, is the time we wait in between areas drawn, such as the small little dots and lines in an image.
*  This feature is necessary for some games that have an AutoClicker prevention, or most games on Roblox.
*  Click Delay is measured in milliseconds, so 1000 click delay is 1 second. 

Now that we understand what those do, lets start drawing. For my example, I'll be using an Interval of 2000, and a Click Delay of 150.
I'll be drawing in paint.net just to showcase, but remember that this program is made for use in games, so have fun!

Now that we've processed our image, tweaked our settings to our liking, and are ready, we can press "Begin Drawing"
You'll see a preview window show up. The hotkeys are as follow:
*  **Shift** = Start Drawing
*  **Alt** = Stop Drawing
*  **Left Control** = Lock/Unlock Preview Position
*  Backslash = Clear Last Preview Position
*  Backspace = Skip Backtracing (This just stops backtracking, it'll set off anti-autoclickers like CRAZY)

We'll press Shift to Start Drawing once we've positioned the image. If you need to change anything before starting, just press Alt to close the preview and stop drawing.

https://github.com/user-attachments/assets/19340124-1943-4e33-9305-b04f40f96227


And that's how you use AutoDraw!

Some additional information:
Free Draw Bypass: This is used in the game Free Draw on Roblox, though I'm unsure of if this is needed for Free Draw anymore.
Alpha Threshold: Much like Luminance, this works on the Alpha(Transparency) layer. The lower it is, the more transparent parts are drawn.

Filters:
This area is a huge hodgepodge of image filters. They're great for improving drawings or speeding things up. Play with them and see what each of them do, there's too much to list here.
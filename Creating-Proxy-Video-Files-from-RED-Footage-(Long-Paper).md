Nicholas Sy

Prof. Toal

CMSI 499

4 May 2018

Creating Proxy Video Files from RED Footage

In an era of the film industry that relies on file-based workflows, efficient pipelines in post-production and visual effects are of increasing importance. With the rise of digital cameras and visual effects, the amount of footage and digital assets for visual effects has skyrocketed, resulting in greater reliance on asset management and consistent pipelines to ensure efficient turnaround. Recent visual effects-heavy blockbusters, such as Avengers: Infinity War, Justice League, Star Wars: The Last Jedi, and Ready Player One, and computer-animated films, such as Coco, Ferdinand, and The Lego Batman Movie, all require a staggering number of digital models, animation, shading, and lighting data to render. With many of these assets needing to be shared with a large number of artists and studios around the world, a strong pipeline is needed to ensure a consistent process and effective asset management. [1] In addition, many of today’s films are generally shooting more hours of footage on digital cameras at high resolutions, requiring more storage and time to log and process throughout the different stages of post-production. 

While these costly big-budget films require more time, their demands for efficiency continue to increase. Thus, software, programs, and add-ons that automate certain processes can maintain consistent technical specifications and settings as well as minimize the likelihood of human error. [1] 

In post-production, one of the areas that could benefit from these kinds of programs is in making proxy files for editorial. While many contemporary films may shoot digitally at resolutions such as 2K, 4K, 6K, or even 8K, these raw video files are too big for non-linear editing systems (NLE), such as Avid, Adobe Premiere, and Final Cut, to process efficiently. This would hamper the ability of the film editor to have immediate access to the vast amount of footage and try to incorporate different shots into the cut. As a result, the raw footage is transcoded into heavily-compressed proxy files that are more manageable for an NLE to process and access during the editing process. These raw camera files are typically transcoded with a variation of Apple ProRes or Avid’s DNxHD codecs at 1080p resolution to accomplish the compression, while still maintaining an appropriate image quality that can be evaluated while editing.

In addition, cinematographers typically capture flat footage with raw digital formats, such as REDCODE RAW for the RED cameras and Arriraw for the Arri Alexa cameras. “Flat” footage typically appears to have low contrast and low saturation, but this allows the colorist more latitude to manipulate the contrast and color of the images. However, filmmakers and producers may be distracted from viewing flat material while editing the footage. Thus, another aspect of transcoding the footage is to apply a temporary color pass to add basic contrast and color balance to the footage, so that the proxies are not distractingly desaturated or lacking contrast. Camera manufactures, such as RED and Arri, provide look-up tables (LUTs), which can be applied to the flat footage and manipulate the raw image data. However, these LUTs have their limits, and it is more common for productions to use digital image technicians (DITs), who are essentially on-set colorists who can perform the first basic color pass of the flat footage before transcoding the video clips for the editorial team.
While appropriate compression and basic color passes are integral aspects of proxies, proper data management is also an important part of this process. In traditional digital post-production workflows, these proxies must be able to retain the metadata of its original source camera files. In this way, when the film is ready for visual effects, color grading, and mastering for distribution, the timeline can be conformed, replacing the proxy video files with the corresponding original source files. This would enable the highest resolution of the final (digital) print of the film, as well as providing more image data for the visual effects artists and colorists. When considering how these proxies and raw source files must be shared with the editorial team (generally editors and assistant editors), the visual effects teams (which includes, but is not limited to modeling, layout, animation, effects/simulations, lighting, shading, compositing, rendering), and the colorist, as well as the number of versions of each cut or shot, the importance of data management becomes readily more apparent. [2]

However, as video resolutions increase and filmmakers utilize multiple cameras to shoot more hours of footage, the time required to transcode and log this footage also increases, requiring more time and, therefore, potentially lowering the efficiency of the post-production pipeline. Contrary to misconception, while digital cameras are able to play back footage immediately, they still must undergo a process to apply the appropriate color pass for the images. In addition, these video files must also typically undergo some form of compression to be able to play smoothly for computers and processors to handle. In other words, while analog film may have to be processed in film labs before it can be viewed, digital footage must also go through a similar corresponding process.

Transcoding raw source camera files, therefore, is a regular process that could use assistance from a program or add-on to contribute to a consistent and efficient pipeline. The process can be automated with the same settings (assuming the production is shooting on the same cameras and with the same video specifications) and log the footage with a minimal amount of human error, which would help properly retain the metadata of each video clip for the duration of post-production.

In this way, this program attempts to produce an automated version of this transcoding process within the Python programming language. While it is true that professional productions would typically save a set of custom settings within transcoding programs, such as Blackmagic’s Davinci Resolve, Adobe Media Encoder, or Pomfort Silverstack, those capabilities will be ignored for the sake of this project. In addition, due to the experience level of this programmer in Python, a few adjustments have been made to adapt to the supported video formats of Python and its libraries. The development of this program utilized 30-second clips of raw 4K footage, capture on a RED One camera. These clips were first converted to TIF files, so they could be processed by Pillow, a fork of the Python Imaging Library (PIL). [3] The program then adds a basic contrast and color filter to the images before being written into a new proxy AVI video file by OpenCV. While these technical specifications are not entirely realistic or accurate in the real post-production world, the above specifications will be utilized in order to produce the best approximation of the transcoding process while using basic Python programming. The remainder of this paper will briefly describe the major processes within the program.
The first major aspect of the program was to create the basic contrast and color filters to be applied to each frame of video. “Contrast” and “Color” are both classes of the ImageEnhance module of Pillow. [4] Both filters, “adjust_contrast” and “adjust_color” are similar in their programming, in that they both need to open each frame of video, apply the filter, and then save the frame with the filter. [5][6] These three tasks are performed with “Image.open,” “ImageEnhance” classes (“.Contrast” and “.Color”), and “out.save,” as seen below:

def adjust_contrast(input_contrast, output_contrast, factor_contrast):
    image = Image.open(input_contrast)
    enhancer_object = ImageEnhance.Contrast(image)
    out = enhancer_object.enhance(factor_contrast)
    out.save(output_contrast)

def adjust_color(input_color, output_color, factor_color):
    image = Image.open(input_color)
    enhancer_object = ImageEnhance.Color(image)
    out = enhancer_object.enhance(factor_color)
    out.save(output_color)

For flexibility in allowing these filters to be applied to different frames of video and video clips, the “input” and “output” arguments were included for both the “adjust_contrast” and “adjust_color” filters, so that different files can be processed by the same two functions. In addition, the use of these same two filters results in the consistency required of post-production pipelines. Finally, a “factor” argument is also included in both functions, to give the ability to adjust the amount of contrast or color enhancement to the images. In this way, the user can easily input their own factors for the transcodes, depending on the cameras, camera exposure, or overall desired look for the scenes.

The second major aspect of the program is to take the filtered frames and to write them to a video file. After much trial and error in finding a proper video converter within Python that could write images into a sequence of frames for video, code from Life2Coding, which utilizes OpenCV, was adapted into the program and is able to convert still images into an AVI video file. [7] This adapted function, called “frames_to_video” is reproduced here:

def frames_to_video(pathIn, pathOut, fps):
    frame_array = []
    files = [f for f in os.listdir(pathIn) if isfile(join(pathIn, f))]

    for i in range(len(files)):
        filename=pathIn + files[i]
        #reading each files
        img = cv2.imread(filename)
        height, width, layers = img.shape
        size = (width,height)
        #inserting the frames into an image array
        frame_array.append(img)

    out = cv2.VideoWriter(pathOut,cv2.VideoWriter_fourcc(*'DIVX'), fps, size)

    for i in range(len(frame_array)):
        # writing to a image array
        out.write(frame_array[i])
    out.release()

As noted with the “adjust_contrast” and “adjust_color” functions, the “frames_to_video” function utilizes the arguments “pathIn,” “pathOut,” and “fps,” creating the flexibility in being able to apply this function to any video clip that needs to be processed. In addition, while the “fps” argument will generally be input as “24” for a production (24 fps is the typical frame rate for feature films), other frame rates can be input in order to process slow-motion footage, for example.

Finally, the remainder of the program allows all three functions to be executed to each video clip. As indicated above, for the purposes of this demonstration, RED 4K footage was pre-converted into 4K TIF files, which will be processed by this program. First, the “adjust_contrast” filter would be applied to each TIF frame and save them as compressed JPEG images in a “contrast” folder before passing them on to the “adjust_color” function. This function would apply the color filter and also save the frames as JPEG images in a “proxy” folder. Finally, these proxy images would be sent to the “frames_to_video” function to be written to a 1920 x 1080 proxy AVI video file. This code is reproduced here:

file_start = 'V1-0002_PyTest_4K_Flat00'
frame_start = 350250
frame_end = 351072

for i in range(frame_start, frame_end):

    adjust_contrast(directory_main + file_start + str(i) + '.tif',
                    directory_contrast + file_start + str(i) + '_contrast.jpg',
                    1.3)
    adjust_color(directory_contrast + file_start + str(i) + '_contrast.jpg',
                 directory_proxy + file_start + str(i) + '_proxy.jpg',
                 1.1)

frames_to_video(directory_proxy, directory_proxy + file_start + '_proxy.avi', 24)

As seen above, the user must input the file name (“file_start”) and frames of each shot (“frame_start” and “frame_end”) to execute the “adjust_color” and “adjust_contrast” functions, since the program is processing TIF files. These inputs, along with the directories defined early in the program (not included in this paper), should also allow the call for the “frames_to_video” function to be automated. The results of each function are displayed below:
 
![](https://www.dropbox.com/s/w710153ukqjamse/V1-0002_PyTest_4K_Flat00350900.tif?dl=0)
RED Raw 4K frame, “flat”.

![](https://www.dropbox.com/s/0hqidrh9np8jwwz/V1-0002_PyTest_4K_Flat00350900_contrast.jpg?dl=0)
Frame after “adjust_contrast” function.

![](https://www.dropbox.com/s/52klk8mzttrx1q2/V1-0002_PyTest_4K_Flat00350900_proxy.jpg?dl=0)
After “adjust_contrast” and “adjust_color” functions for final proxy video frame.

While these adjustments may appear very subtle at first, comparing the original flat frame to the proxy video frame shows the noticeable improvement in contrast and color, so that the video footage is generally more visually pleasing.

When assessing the effectiveness of the program, it is successful in performing all of the functions necessary to add basic contrast and saturation to the flat video footage and produce a compressed video file, which plays smoothly without any noticeable loss in image quality. However, the speed of the program was rather slow, with a 34-second 4K clip taking approximately 20 minutes to transcode, which is ultimately contradictory to the program’s original intent of creating a more efficient transcoding process. The 822 frames took 15 minutes to produce filtered JPG files, and an additional 5 minutes to write the AVI video file. By comparison, a professional program for transcoding, such as Davinci Resolve, on a reasonably fast computer can process the clip in a minute or two. However, this may be due to the Python program requiring an input of large TIF files, which are supported by Pillow. The amount of storage space for these TIF files as well as all of the intermediary JPEG frames also adds a significant amount of unnecessary storage use, which could potentially be improved in further development of this program. Despite these shortcomings, overall, this Python program is also quite powerful for being able to handle 4K images without crashing, especially when considering the simplicity of the coding. Further development on this program could potentially make the program more powerful and efficient, or perhaps an add-on to a program like Davinci Resolve or Adobe Media Encoder would be a more effective way to address a more efficient and automated transcoding process.

References

1. V. Kazakov, “The Role of Python in Visual Effects Pipeline,” Sep. 2016. [Online]. Available:
https://www.theseus.fi/bitstream/handle/10024/115922/Kazakov_Vladislav.pdf?sequence=1 

2. D. Govil, “Python for Feature Films: Programming Images to Life,” Dhruv Govil. [Online]. 
Available: http://dgovil.com/blog/2016/11/30/python-for-feature-film/.

3. J. Echessa, “Image Processing in Python with Pillow,” AuthO, Apr. 2017. [Online]. 
Available: https://auth0.com/blog/image-processing-in-python-with-pillow/

4. A. Clark, “Pillow (PIL Fork) 3.0.0 documentation,” ReadTheDocs, 2015. [Online]. 
Available: https://pillow.readthedocs.io/en/3.0.x/index.html

5. I. B. Cicourel, “Image Manipulation in Python,” Codementor, Sep 2016. [Online]. Available: 
https://www.codementor.io/isaib.cicourel/image-manipulation-in-python-du1089j1u

6. “How to use Pillow, a fork of PIL,” Python for Beginners, Nov. 2013. [Online]. Available:  
http://www.pythonforbeginners.com/gui/how-to-use-pillow

7. “Convert Image Frames to Video File using OpenCV in Python ,” Life2Coding. [Online]. 
Available: https://www.life2coding.com/convert-image-frames-video-file-using-opencv-python/
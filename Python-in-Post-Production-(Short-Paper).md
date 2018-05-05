Nicholas Sy

Prof. Toal

CMSI 499

2 May 2018

Python in Post-Production

The film industry has experienced an increase of digital media to manage. More films are shooting on digital cameras, rather than traditional celluloid film stock. In addition, more films are utilizing digital computer-generated (CG) visual effects, from 1973’s Westworld to the recent Marvel blockbuster Avengers: Infinity War. Feature-length CG animated films, from Toy Story to the upcoming Incredibles 2, may even need more assets, since every pixel on screen is ultimately created digitally within the computer. As more films require more digital assets—both camera media and visual effects assets—to manage, computers continue to become more important in visual effects pipelines and workflows, automating routine tasks to increase consistency in settings as well as minimizing human error. [1]

The language Python has recently developed into a popular programming language. Developed in 1989 by Guido van Rossum in the Netherlands, Python was designed to be a successor to the ABC language with compatibility with the Amoeba operating system. The language was also named after Monty Python, specifically Monty Python’s Flying Circus. Python 2.0 was released in 2000, and Python 3.0 was released in 2008. [2] In recent decades, the language has developed a reputation for its simple, easy-to-learn syntax. In addition, the language is well-documented and draws from a large community for user support. For these reasons, the use of Python can help speed the development of programs and software. Python is among the top five most popular programming languages, with Java, C, C++, and C#, and is used by major companies, including Google, Netflix, and NASA. [1]

Python has also been important in visual effects and animation houses in the film industry. In 1996, George Lucas’s visual effects company, Industrial Light & Magic (ILM)—responsible for the effects from films such as Star Wars, Jurassic Park, and even Forrest Gump—began taking on films with more visual effects shots. At the time, ILM delivered only about 15-30 shots per show. But as the company began to prepare for the CG-heavy Star Wars prequels, the company began searching for programs to control a larger, more complex pipeline. Just as programmers found Python to be simple yet powerful, ILM turned to Python 1.4 to replace the Unix shell scripting that they were using. With films constantly in production at ILM, quick development and integration of the new program was essential, and Python was able to contribute to this speedy development. In addition, its compatibility with other programming languages allowed Python to call functions within the existing software system, even if they were written in C or C++. Eventually, even some non-technical users were able to learn enough Python to develop plug-ins or modify existing scripts. Ultimately, it allowed ILM to better control consistent universal models and looks for each of their films in production. Python was integrated as software extensions and add-ons to ILM’s proprietary software and tools. An additional benefit from Python is its cross-platform support, allowing ILM to integrate large-scale PC hardware and Linux, saving the studio money on hardware costs. Since 1996, ILM has continued to use Python 1.4, 1.5, and 2.1, and yet to find another solution that is just as simple and powerful. [3]

Similarly, animation studios have also found uses for Python within their production pipelines. Following the success of CG-animated films, Walt Disney Animation Studios began transitioning from traditional 2D to 3D computer animation, most notably with 2005’s Chicken Little. As of 2011, the animation studio has used Python in a variety of their in-house tools, such as general scripting in Maya, lighting controls, scene navigation, and art version control systems. As in the case with ILM, Walt Disney Animation chose to use Python for its powerful performance as well as its cheaper development and support costs, due to the faster development times and the large community of Python users. [4]

Pixar Animation Studios, the studio responsible for the first feature-length CG-animated film, Toy Story (1995), has also developed many open-source software that are readily used throughout the animation and visual effects industry. Pixar’s rendering system, Renderman, for instance is used by Pixar itself along with visual effects companies, such as ILM, the Moving Picture Company (MPC), and Milk. Pixar developed a plug-in that can be integrated with Python applications. Such a plug-in for Python compatibility suggests the popularity and importance of Python in the visual effects industry. [5] Another system developed by Pixar is Universal Scene Description (USD), a system that handles organized scene description, typically for full-CG scenes. Like Renderman, USD is able to integrate with Python applications, but the system also includes actual Python packages within the software. [6] One final example of a tool from Pixar is OpenTimelineIO, a format that contains editorial information from a video editing timeline, such as Avid Media Composer or Adobe Premiere. This helps bring editorial information to animation systems, which can be helpful throughout the production of an animated project. This software is primarily written using Python. [7]

Beyond Python’s popularity within certain studios for software development and integration, Python also contributes to global visual effects pipelines. With the rising number of visual effects shots in a typical blockbuster, as well as an in increase in complexity of each of these shots, large visual effects companies must meet the added demands in the film industry. Such visual effects companies, such as ILM, Double Negative, MPC, and (now-bankrupt) Rhythm & Hues, have offices and campuses around the world to address these high demands. In this way, different kinds of visual effects shots or stages can be divided among a greater number of people. The offices around the world also make efficient use of time, as the differing time zones allow visual effects to be continuously worked on around the clock. In order to manage the number of assets that must be shared among the different visual effects artists and campuses, a global pipeline must be established. As described above, software that automate routine tasks can allow consistency across the different offices, as well as contributing to the overall efficiency of the delivery of the visual effects shots, with minimal human error. [1]

This general asset management and tracking for an overall visual effects pipeline is one of two main uses of Python in post-production. While this kind of software may not always have the most visible results, the efficiency achieved can be effective in meeting the growing demands for visual effects in the film industry. The second major use of Python is in post-production is in image manipulation. Python allows some direct image manipulation within the Pillow library (a fork of the Python Imaging Library, or PIL) as well as video manipulation with OpenCV. [8][9] However, these functions may be slower or less powerful than when Python is paired with an existing, more-established program. As a result, Python is more often seen as add-ons and plug-ins for popular visual effects software, such as Maya, Houdini, Nuke, and Blender. [1] As demonstrated with the examples for Pixar and Walt Disney Animation, these studios can write scripts and programs in Python to automate, customize, and standardize certain settings and parameters within these popular programs, as well as in-house systems and tools. This can allow greater control on these programs for a desired effect, as well as create uniform settings across the artists working on the show. This ultimately funnels back to contributing to an efficient production pipeline, saving time and money and minimizing the potential for human error.

Overall, Python’s easy-to-learn syntax and compatibilities with different platforms, software, and languages has allowed it to be a simple yet powerful choice for programmers to quickly develop programs and tools within the post-production and visual effects pipelines. These applications of Python have created flexibility in how an entire visual effects team develops certain effects for a project as well as proper file and asset management. These characteristics have also contributed to Python being integral to efficient pipelines, saving studios resources as they meet the rising demands of visual effects in modern blockbusters and animated features.
	
References

1. V. Kazakov, “The Role of Python in Visual Effects Pipeline,” Sep. 2016. [Online]. Available:
https://www.theseus.fi/bitstream/handle/10024/115922/Kazakov_Vladislav.pdf?sequence=1 

2. “History of Python,” Wikipedia. [Online]. Available: 
https://en.wikipedia.org/wiki/History_of_Python

3. T. Fortenberry, “Python Success Stories: Industrial Light & Magic,” Python. [Online]. 
Available: https://www.python.org/about/success/ilm/.

4. D. Greenfield, “Python at Walt Disney Animation Studios,” Read the Docs, May 2011. 
[Online]. Available: https://pydanny-event-notes.readthedocs.io/en/latest/socalpiggies/20110526-wda.html

5. “PRMan for Python,” Renderman, April 2009. [Online]. Available: 
https://renderman.pixar.com/resources/RenderMan_20/prmanForPython.html

6. “Universal Scene Description (USD): Overview and Purpose,” Pixar Graphics. [Online]. 
Available: 
https://graphics.pixar.com/usd/docs/api/_usd__overview_and_purpose.html

7. “OpenTimelineIO,” Pixar Animation Studios. [Online]. Available: http://opentimeline.io/

8. I. B. Cicourel, “Image Manipulation in Python,” Codementor, Sep 2016. [Online]. Available: 
https://www.codementor.io/isaib.cicourel/image-manipulation-in-python-du1089j1u

9. “Convert Image Frames to Video File using OpenCV in Python ,” Life2Coding. [Online]. 
Available: https://www.life2coding.com/convert-image-frames-video-file-using-opencv-python/
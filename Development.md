Strabo is written in C#. To develop Strabo you need to install:
Visual Studio, [Nuget](https://www.nuget.org/), and [EmguCV](http://www.emgu.com/wiki/index.php/Main_Page) (current Strabo uses emgucv-windows-universal-cuda2.9.0.1922)

If you install Nuget and Visual Studio successfully, all the required references should be downloaded automatic ([package-restore](https://docs.nuget.org/consume/package-restore)) except EmguCV. You need to manually add the missing EmguCV dlls and x86 version OpenCV dlls (included in the EmguCV download) to your Strabo solution.
**Add OpenCV dlls (unmanaged dlls)**

If you see this:
[[images/missing-dlls.png|center|frame|Column menu]]

You need to either locate the OpenCV dlls in your EmguCV download or download the dlls here: [opencv-dlls](https://dl.dropboxusercontent.com/u/992427/opencv-dlls.zip)

Then first remove all the dlls in your project with yellow exclamation marks and click to add existing files:
[[images/add-items.png|center|frame|Column menu]]

Navigate to the OpenCV dlls and add as links:
[[images/add-as-links.png|center|frame|Column menu]]

If you still see yellow exclamation marks in your project, uninstall Tesseract using Nuget and reinstall it again


**IMPORTANT** Please only use Nuget to install any third-party libraries. Please make sure the third-party libraries have a license that allows commercial usage without open source commercial development. For example, we should use third-party libraries with Apache license but not GPL.

You need to have Nuget package-restore
https://docs.nuget.org/consume/package-restore


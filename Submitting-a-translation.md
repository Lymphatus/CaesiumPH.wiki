### Submitting a translation
CaesiumPH is written in Qt and its strings are stored in .ts files, which are plain XML. This file is then converted to a .qm binary file, used by the application while running.  

This process has three main steps: translation, release and pull.  
The first step can be achieved without any specific software but a text editor (even if this is not the fastest way to do it) while the second needs the `lrelease` tool, included in the Qt distribution. The third will pull your code to the CaesiumPH repository.

This page will show you the "Qt way" to translate files and how you can submit them to the project after you're done.

#### Step 1: Translate
##### Download the Qt Linguist tool
The Qt Linguist tool is available for through the Qt distribution. You can get it at [their official page](http://www.qt.io/download-open-source/).
##### Get the base .ts file
Once you have installed the Qt framework, you can start by getting the official base .ts file from the repository. [Fork](https://guides.github.com/activities/forking/) the CaesiumPH repository and navigate to the `translation` folder. You will have a `caesiumph_en_US.ts` file in there, and that's all you need to get started. 
##### Start with the translation
Qt Linguist is a pretty powerful tool, but it's easy to use. It should be pretty intuitive how to use it, but you can visit the [official reference](http://doc.qt.io/qt-5/linguist-translators.html) if you need help. Save the file as `caesiumph_--_**.ts`, where the `--` is a lowercase, two-letter ISO 639 language code, and `**` is an uppercase, two- or three-letter ISO 3166 country code. For example, the American English file is named `caesiumph_en_US.ts`.
##### Add it to the .pro file
In order to make the translation support effective for future updates, you need to add your file to the project by adding a line to `CaesiumPH.pro`, as for this example:
![](http://saerasoft.com/storage/302b5677bf9b1a2ad1349def799f88ff0735101d.png)
#### Step 2: Release
##### Use Qt Linguist to create a .qm file
Once you have finished and saved your work, go to `File -> Release as...` in the Qt Linguist and release the .qm file using the same naming convention you used for the .ts file. Finish. Simple, uh?  
Be sure both files you created are in the `translation` folder in your CaesiumPH clone and you are ready to make a pull request.
#### Step 3: Make a pull request
We are almost done! [Make a pull request](https://guides.github.com/activities/forking/#making-a-pull-request) as described in the link and it will be merged if it's all ok. As reference, you can have a look at the [cn_ZH pull request](https://github.com/Lymphatus/CaesiumPH/pull/9/files) to be sure you've done all the work correctly.

**Done! Thanks for the contribution!**  
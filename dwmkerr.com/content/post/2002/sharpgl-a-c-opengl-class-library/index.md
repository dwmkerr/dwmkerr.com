---
author: Dave Kerr
type: posts
categories:
- CodeProject
date: "2002-11-04T00:00:00Z"
description: "SharpGL is a project that lets you use OpenGL in your Windows Forms or WPF applications with ease With all OpenGL functions up to the latest 4.2 release, all major extensions, a…"
draft: false
slug: sharpgl-a-c-opengl-class-library
tags:
- CodeProject
title: "SharpGL: A C# OpenGL Class Library"
lastmod: "2014-04-07"
codeproject_id: 3144
codeproject_url: "https://www.codeproject.com/Articles/3144/SharpGL-a-C-OpenGL-class-library"
wayback_url: "https://web.archive.org/web/20241113105925/https://www.codeproject.com/Articles/3144/SharpGL-a-C-OpenGL-class-library"
wayback_date: "13 November 2024"
license: "GPL3"
original_backup: true
---

- [Source on GitHub](https://github.com/dwmkerr/sharpgl)
- [Download the Visual Studio 2010 Extensions](http://visualstudiogallery.msdn.microsoft.com/ba57efa3-4061-4cdf-97f5-51715c4f120a)
- [Download the Visual Studio 2012/2013 Extensions](http://visualstudiogallery.msdn.microsoft.com/b61cc443-4790-42b7-b7ab-2691119667d2)
- [Download Samples](/sharpgl-a-c-opengl-class-library/) - 4.8 MB
- [Download Core Binaries.zip](/sharpgl-a-c-opengl-class-library/) - 984 KB

![](SharpGL-Logo.jpg)

SharpGL is a project that lets you use OpenGL in your Windows Forms or WPF applications with ease! With all OpenGL functions up to the latest 4.2 release, all major extensions, a powerful scene graph and project templates for Visual Studio, you have all the tools you need to create compelling 3D applications - or to port existing code to a new platform.

Too busy to read the introduction to SharpGL? Check out the [Getting Started Guide](/opengl-in-net-getting-started/) instead.

A picture paints a thousand words, so let's see some screenshots first!

**Cel Shading** - This is the latest sample, it shows you how to use modern OpenGL features like Vertex Buffers and Shaders. It will be written up as as complete article soon.

![](frontscreen.png)

**Radial Blur** - The Radial Blur Sample shows how you can create advanced lighting effects using standard OpenGL functions.

![](RadialBlurSample.jpg)

**Utah Teapot WPF Sample** - Direct OpenGL Rendering in a WPF application - with no airspace or Windows Forms Host objects. The SharpGL OpenGLControl provides an OpenGL rendering surface directly in your application.

![](WpfTeapotSample.jpg)

**Texturing Sample** - Speed up OpenGL development by utilising classes like the Texture class, used to load and transform image data into OpenGL textures.

![](TexturesSample.jpg)

**Hit Testing Sample** - By deriving scene elements from IBoundable, you can let your own custom classes participate in hit testing.

![](HitTestSample.jpg)

## What is SharpGL?

SharpGL is a collection of class libraries that let you use OpenGL functionality in your code. Class libraries are:

**SharpGL** - Contains the main OpenGL object - this object wraps all OpenGL functions, enumerations and extensions.

**SharpGL.SceneGraph** - Contains all wrappers for OpenGL objects and Scene Elements - Lights, Materials, Textures, NURBs, Shaders and more.

**SharpGL.WinForms** - Contains Windows Forms Controls for your applications.

**SharpGL.WPF** - Contains WPF Controls for your applications.

**SharpGL.Serialization** - Contains classes used to load geometry and data from 3D Studio Max files, Discreet obj files and trueSpace files.

Between these libraries, SharpGL gives to a wrapper to **all** current OpenGL functions, all major extensions and a rich set of objects for advanced functionality. You can use SharpGL to perform 'traditional' OpenGL drawing or you can use the SceneGraph to implement more application specific tasks.

## How do I use SharpGL?

It's simple! If you have a chunk of code like the below:

```text
//  Set the line width and point size.
glLineWidth(3.0f);
glPointSize(2.0f);
```

Then it would be written as:

```text
//  Get a reference to the OpenGL object.
OpenGL gl = openGLCtrl1.OpenGL;

//  Set the line width and point size.
gl.LineWidth(3.0f);
gl.PointSize(2.0f);
```

This is the first fundamental - **any OpenGL function that begins with 'gl' or 'glu' is a member function of the SharpGL.OpenGL object, with the 'gl' or 'glu' removed.**

This takes care of the most basic functions - however, there is an exception to this rule. The code below:

```text
//  Set the color.
glColor3f(0.5f, 0.5f, 0.5f);

//  Output some vertices.
glVertex3f(2.0f, 3.0f 4.0f);
glVertex4f(2.0f, 1.0f, 10.0f, 1.0f);
```

Would be written as:

```text
//  Set the color.
gl.Color3(0.5f, 0.5f, 0.5f);

//  Output some vertices.
gl.Vertex3(2.0f, 3.0f 4.0f);
gl.Vertex4(2.0f, 1.0f, 10.0f, 1.0f);
```

Note the absense of the 'f' at the end of the function. This is the second fundamental - **SharpGL wrapper functions never have a type postfix**. OpenGL functions often end in 'f' (for float), 'fv' (for float vector), 'i' (for integer) and so on. We do not need to have unique names in C# so we do not apply these postfixes to the function name. We do keep the number however - as in the case where arrays are passed in, the wrapper needs to know how many elements are to be used.

This takes care of functions that take fundamental types as parameters. For other types of functions, we have one more thing to remember. The code below:

```text
//  Set the polygon mode.
glPolygonMode(GL_FRONT, GL_FILL);
```

is written as:

```text
//  Set the polygon mode.
gl.PolygonMode(OpenGL.GL_FRONT, OpenGL.GL_FILL);
```

or:

```text
//  Set the polygon mode.
gl.PolygonMode(PolygonFace.Front, PolygonMode.Fill);
```

This describes the final fundamental. **OpenGL constants are all defined as constant members of the SharpGL.OpenGL class, and have exactly the same names**.

This takes care of how 'standard' C OpenGL code would be written using SharpGL. As an aid to the programmer, many of the standard OpenGL functions have overloads that take strong types. In the snippet above (PolygonMode) we can use OpenGL constants or the PolygonFace and PolygonMode enumerations - both are perfectly valid. The first is more in line with typical C code, the second gives the developer more in the way of intellisense to aid them.

## Coding with SharpGL

Coding with SharpGL is very straightforward. Some of the benefits you will notice are:

**Code Hints and Intellisense**

![](Screenshot_CodeHints.png)

All core OpenGL functions are fully documented, meaning you get the information you need as you type - less looking through The Red Book and more productivity.

**Enumerations for Core Functions**

![](Screenshot_Enumerations.png)

Improve readability and reduce errors by using type-safe enumerations for core functions.

**Extensions and Core Support to 4.2**

![](Screenshot_Extensions.png)

All major extension functions available, deprecated functions are marked as deprecated, extensions that have made it into the standard are present both in extension form and core form.

## Your first SharpGL Application

You can have a SharpGL application running in five minutes - here's how.

**1. Install the SharpGL Visual Studio Extension**

Download the SharpGL Visual Studio Extension and extract it. Double click on the \*.vsix file - the install confirmation will be shown. Choose 'Install'.

![](ConfirmInstallation.png)

**2. Run Visual Studio and create a New Project**

Run Visual Studio and choose 'New Project'. You'll see that under C# there are two new templates - SharpGL Windows Forms Application and SharpGL WPF Application. Choose your preferred platform.

![](NewWpfApplication.png)

**3. Run the Application**

Hit Ctrl-F5 or press 'Run'. Your new SharpGL application runs up, showing a rotating pyramid. You have three functions by default:

OpenGLDraw - Used to do OpenGL rendering.
OpenGLInitialized - Used to perform any OpenGL initialization.
Resize - Used to create a projection transformation.

The code that comes with the template does the basic for you - and there are many sample applications provided with the source code as baselines for your own project.

![](WpfApp.png)

## Related Articles

SharpGL is big. OpenGL is big and very mature now. Rather than squeeze too much detail into this article, I will write separate articles on specific topics. If you have any suggestions or questions then please comment below.

[OpenGL in .NET - Getting Started](/opengl-in-net-getting-started/)

[SharpGL Documentation](https://github.com/dwmkerr/sharpgl/wiki)

[Using SharpGL in a WPF Application](https://web.archive.org/web/2024//using-opengl-in-a-wpf-application/)

## Keep Up To Date

Up to date information on SharpGL development is available from the [SharpGL CodePlex](http://sharpgl.codeplex.com) site or the [SharpGL GitHub](https://github.com/dwmkerr/sharpgl) site. You can always get the latest binaries from Nuget, just check out the [Getting Started Guide](/opengl-in-net-getting-started/).

I write about various interesting areas I come across when developing SharpGL on my blog at [http://www.dwmkerr.com](http://www.dwmkerr.com/).

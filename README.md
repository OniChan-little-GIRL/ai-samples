# Android AI Sample Catalog

![Android AI Sample Catalog screenshots](https://developer.android.com/static/ai/assets/images/ai_catalog_screenshot_1440.png)

This folder contains the Android AI Sample catalog, a stand alone application giving you access to 
individual self-contained samples illustrating some of the Generative AI capabilities unlocked by 
some of Google's models.

> **Note:** These samples are intended to showcase specific AI capabilities in isolation, and they may use
> simplified code. They are demo not intended to be used as production-ready code.
> For best practices follow our documentation and check
> [Now In Android](https://github.com/android/nowinandroid)

> **Requires Firebase setup** the samples relying on Google Cloud models (Gemini Pro, Gemini Flash, etc...) 
> require setting up a Firebase project and connecting the app to Firebase (read more [here](https://firebase.google.com/docs/ai-logic/get-started?platform=android&api=dev#set-up-firebase)).   

> 🚧 **Work-in-Progress:** we are working on bringing more samples into the application.

## How to run

1. Clone the repository
2. Open the whole project in Android Studio.
3. Set up a Firebase project and connect your app to Firebase by adding your Firebase configuration 
file (`google-services.json`) to the `/app` directory. Read more in the [Firebase documentation](https://firebase.google.com/docs/ai-logic/get-started?platform=android&api=dev#set-up-firebase) and the [Android-specific setup guide](https://firebase.google.com/docs/android/learn-more?authuser=0#google-services-plugin-and-file).
4. Sync & Run `app` configuration

The app will open with the samples list screen that allows you to navigate throughout the different 
available samples.

## Samples
Here is the list of samples you can find in the `/samples` folder:

| Samples                                                                                                                           |                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
|:----------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <img src="samples/gemini-hybrid/gemini_hybrid.png" width="150" alt="Gemini Hybrid sample">                                         | ✨📱☁️ **Hybrid Inference**: <br>A sample demonstrating a hybrid approach to generative AI, utilizing both on-device (Gemini Nano via ML Kit) and cloud-based (Gemini via Firebase AI SDK) models. It showcases how to fallback to the cloud when on-device capabilities are unavailable.<br><br><br><br> **[> Browse code](samples/gemini-hybrid)**<br><br>                                                                                                          |
|                                                                                                                                   |                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| <img src="samples/gemini-image-chat/android_nano_banana.png" width="150" alt="Gemini Image Chat sample">                          | ✨🖼️🍌 **Gemini Image Chat**:<br>A chatbot app using the new [Gemini 3 Pro Image model](https://deepmind.google/models/gemini-image/pro/) (a.k.a. "Nano Banana Pro") enabling image generation and iterations via conversation with the Gemini model. Ask the model to generate an image and ask for tweaks in the chat.<br><br><br><br> **[> Browse code](samples/gemini-image-chat)**<br><br>                                                                      |
|                                                                                                                                   |                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| <img src="samples/gemini-chatbot/gemini_chatbot.png" width="150" alt="Gemini Chatbot sample">                                     | ✨🗣️ **Gemini Chatbot**:<br>A chatbot app using the Gemini Flash model. You can tweak the [system instructions](https://firebase.google.com/docs/ai-logic/system-instructions) in the model configuration to change the tone or the persona of the model.<br><br><br><br> **[> Browse code](samples/gemini-chatbot)**<br><br>                                                                                                                                        |
|                                                                                                                                   |                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| <img src="samples/gemini-multimodal/gemini_multimodal.png" width="150" alt="Gemini Multimodal sample">                            | ✨📸 **Gemini Multimodal**:<br>A sample leveraging the [multimodal capabilities](https://developer.android.com/ai/gemini/developer-api#generate-text-from-media) of the Gemini Flash model (in this case text and image-to-text) to let you prompt the model with an image.<br><br><br><br> **[> Browse code](samples/gemini-multimodal)**<br><br>                                                                                                                    |
|                                                                                                                                   |                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| <img src="samples/genai-summarization/nano_summarization.png" width="150" alt="Gemini Nano summarization sample">                 | ✨📱📰 **On-device Summarization**: <br>A sample letting you summarize text on-device using Gemini Nano via the [GenAI Summarization API](https://developers.google.com/ml-kit/genai/summarization/android).<br><br><br><br> **[> Browse code](samples/genai-summarization)**<br><br>                                                                                                                                                                                 |
|                                                                                                                                   |                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| <img src="samples/genai-image-description/nano_image_description.png" width="150" alt="Gemini Nano Image description">            | ✨📱🔍 **On-device Image Description**: <br>A sample letting you generate image descriptions using Gemini Nano via the [GenAI Image Description API](https://developers.google.com/ml-kit/genai/image-description/android).<br><br><br><br> **[> Browse code](samples/genai-image-description)**<br><br>                                                                                                                                                              | 
|                                                                                                                                   |                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| <img src="samples/genai-writing-assistance/nano_rewrite.png" width="150" alt="Gemini Nano Rewrite">                               | ✨📱🖋️ **On-device Writing Assistance**: <br>A sample letting you proofread and rewrite text using Gemini Nano via the [GenAI Rewriting API](https://developers.google.com/ml-kit/genai/rewriting/android).<br><br><br><br> **[> Browse code](samples/genai-writing-assistance)**<br><br>                                                                                                                                                                            |
|                                                                                                                                   |                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| <img src="samples/gemini-image-chat/android_nano_banana.png" width="150" alt="Nanobanana sample">                                 | 🖼️🍌 **Nanobanana**: <br>A sample using [Gemini 3.1 Flash Image model](https://developer.android.com/ai/gemini) (a.k.a. \"Nano Banana\") to generate images of landscapes, objects and people in various artistic style.<br><br><br><br> **[> Browse code](samples/nanobanana)**<br><br>                                                                                                                                                                            |
|                                                                                                                                   |                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| <img src="samples/magic-selfie/magic_selfie.png" width="150" alt="Magic Selfie sample">                                           | 🖼️📸 **Magic Selfie**: <br>A sample using [ML Kit subject Segmentation SDK](https://developers.google.com/ml-kit/vision/subject-segmentation/android) to remove the background behind a person, and Nano Banana to generate new background.<br><br><br><br> **[> Browse code](samples/magic-selfie)**<br><br>                                                                                                                                                       |
|                                                                                                                                   |                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| <img src="samples/gemini-video-summarization/gemini_video_summarization.png" width="150" alt="Gemini Video Summarization sample"> | ✨🎥 **Gemini Video Summarization**: <br>A sample using Gemini Flash to [summarize videos](https://firebase.google.com/docs/ai-logic/analyze-video?api=dev) leveraging the [large file support](https://firebase.google.com/docs/ai-logic/solutions/cloud-storage).<br><br><br><br> **[> Browse code](samples/gemini-video-summarization)**<br><br>                                                                                                                   |
|                                                                                                                                   |                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| <img src="samples/gemini-video-metadata-creation/gemini_video_metadata.png" width="150" alt="Gemini Video Metadata sample">       | ✨🎥 **Gemini Video Metadata Creation**: <br>A sample using Gemini Flash to generate thumbnails, descriptions, hashtags, account tags, chapters and links from a video. This sample leverages the ability to provide a [Youtube video link](https://firebase.google.com/docs/ai-logic/input-file-requirements?api=dev#provide-file-using-url) to the model context for inference.<br><br><br><br> **[> Browse code](samples/gemini-video-metadata-creation)**<br><br> |
|                                                                                                                                   |                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| <img src="samples/gemini-live-todo/gemini_live_todo.png" width="150" alt="Gemini Live API to-do sample">                          | ✨🗣️ **Gemini Live API To-do App**: <br>A to-do list app using the [Gemini Live API](https://developer.android.com/ai/gemini/live) to let the user interact with Gemini via voice to update the todo list.<br><br><br><br> **[> Browse code](samples/gemini-live-todo)**<br><br>                                                                                                                                                                                     |

## Reporting issues

You can report [issues with the samples](https://github.com/android/ai-samples/issues) using
this repository. When doing so, make sure to specify which sample you are referring to.

## Contributions

We aren't open to contribution to this project at the moment.

## License

```
Copyright 2023 The Android Open Source Project
 
Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    https://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
```

---

# Firebase AI Logic Guide

This guide shows you how to get started making calls to the Gemini API
directly from your app using the Firebase AI Logic client SDKs
for your chosen platform.

## Prerequisites

### Swift

This guide assumes that you're familiar with using Xcode to develop apps for
Apple platforms (like iOS).

Make sure that your development environment and Apple platforms app meet
these requirements:

- Xcode 26.2 or higher
- Your app targets iOS 15 or higher, or macOS 12 or higher

### Kotlin

This guide assumes that you're familiar with using Android Studio to develop
apps for Android.

Make sure that your development environment and Android app meet these
requirements:

- Android Studio (latest version)
- Your app targets API level 21 or higher

### Java

This guide assumes that you're familiar with using Android Studio to develop
apps for Android.

Make sure that your development environment and Android app meet these
requirements:

- Android Studio (latest version)
- Your app targets API level 21 or higher

### Web

This guide assumes that you're familiar with using JavaScript to develop
web apps. This guide is framework-independent.

Make sure that your development environment and web app meet these
requirements:

- *(Optional)* Node.js
- Modern web browser

### Dart

This guide assumes that you're familiar with developing apps with Flutter.

Make sure that your development environment and Flutter app meet these
requirements:

- Dart 3.2.0+

### Unity

This guide assumes that you're familiar with developing games with Unity.

Make sure that your development environment and Unity game meet these
requirements:

- Unity Editor 2021 LTS or newer

### Check out helpful resources

### Swift

#### Try out the quickstart app

Use the quickstart app to try out the SDK quickly and see a complete
implementation of various use cases. Or use the quickstart app if you don't
have your own Apple platforms app. To use the quickstart app, you'll need to
[connect it to a Firebase project](https://firebase.google.com/docs/ai-logic/get-started#set-up-firebase).

[Go to the quickstart app](https://github.com/firebase/quickstart-ios/tree/main/firebaseai)

#### Watch a video tutorial

[Video](https://www.youtube.com/watch?v=ukyUxcXlwaI)

This video demonstrates how to get started with Firebase AI Logic by
building a real-world AI-powered meal planning app that generates recipes from
a text prompt.

You can also download and explore the codebase for the app in the video.

[View the codebase for the video's app](https://github.com/FirebaseExtended/firebase-video-samples/tree/main/firebase-ai-friendly-meals/apple)

<br />


<br />

### Kotlin

#### Try out the quickstart app

Use the quickstart app to try out the SDK quickly and see a complete
implementation of various use cases. Or use the quickstart app if you don't
have your own Android app. To use the quickstart app, you'll need to
[connect it to a Firebase project](https://firebase.google.com/docs/ai-logic/get-started#set-up-firebase).

[Go to the quickstart app](https://github.com/firebase/quickstart-android/tree/master/firebase-ai)

#### Watch a video tutorial

[Video](https://www.youtube.com/watch?v=0UoReIOwC-Q)

This video demonstrates how to get started with Firebase AI Logic by
building a real-world AI-powered meal planning app that generates recipes from
a text prompt.

You can also download and explore the codebase for the app in the video.

[View the codebase for the video's app](https://github.com/FirebaseExtended/firebase-video-samples/tree/main/firebase-ai-friendly-meals/android)

<br />


<br />

### Java

#### Try out the quickstart app

Use the quickstart app to try out the SDK quickly and see a complete
implementation of various use cases. Or use the quickstart app if you don't
have your own Android app. To use the quickstart app, you'll need to
[connect it to a Firebase project](https://firebase.google.com/docs/ai-logic/get-started#set-up-firebase).

[Go to the quickstart app](https://github.com/firebase/quickstart-android/tree/master/firebase-ai)

#### Watch a video tutorial

[Video](https://www.youtube.com/watch?v=0UoReIOwC-Q)

This video demonstrates how to get started with Firebase AI Logic by
building a real-world AI-powered meal planning app that generates recipes from
a text prompt.^*^

You can also download and explore the codebase for the app in the video.

[View the codebase for the video's app](https://github.com/FirebaseExtended/firebase-video-samples/tree/main/firebase-ai-friendly-meals/android)

^* *This video and its app are in Kotlin, but they can still
help Java developers understand the basics about how to get started with
Firebase AI Logic.*^

### Web

#### Try out the quickstart app

Use the quickstart app to try out the SDK quickly and see a complete
implementation of various use cases. Or use the quickstart app if you don't
have your own web app. To use the quickstart app, you'll need to
[connect it to a Firebase project](https://firebase.google.com/docs/ai-logic/get-started#set-up-firebase).

[Go to the quickstart app](https://github.com/firebase/quickstart-js/tree/master/ai/ai-react-app)

### Dart

#### Try out the quickstart app

Use the quickstart app to try out the SDK quickly and see a complete
implementation of various use cases. Or use the quickstart app if you don't
have your own Flutter app. To use the quickstart app, you'll need to
[connect it to a Firebase project](https://firebase.google.com/docs/ai-logic/get-started#set-up-firebase).

[Go to the quickstart app](https://github.com/firebase/flutterfire/tree/main/packages/firebase_ai/firebase_ai/example)

#### Watch a video tutorial

[Video](https://www.youtube.com/watch?v=LEG50u4nwRc)

This video demonstrates how to get started with Firebase AI Logic by
building a real-world AI-powered meal planning app that generates recipes from
a text prompt.

You can also download and explore the codebase for the app in the video.

[View the codebase for the video's app](https://github.com/FirebaseExtended/firebase-video-samples/tree/main/firebase-ai-friendly-meals/flutter)

<br />


<br />

### Unity

#### Try out the quickstart app

Use the quickstart app to try out the SDK quickly and see a complete
implementation of various use cases. Or use the quickstart app if you don't
have your own Unity game. To use the quickstart app, you'll need to
[connect it to a Firebase project](https://firebase.google.com/docs/ai-logic/get-started#set-up-firebase).

[Go to the quickstart app](https://github.com/firebase/quickstart-unity/tree/master/firebaseai/testapp)

## **Step 1**: Set up a Firebase project and connect your app

1. Sign into the [Firebase console](https://console.firebase.google.com/),
   and then select your Firebase project.

   <br />

   Don't already have a Firebase project?

   <br />

   If you don't already have a Firebase project, click the button to create a
   new Firebase project, and then use either of the following options:
   - **Option 1** : Create a wholly new Firebase project (and its underlying
     Google Cloud project automatically) by entering a new project name in the
     first step of the workflow.

   - **Option 2** : "Add Firebase" to an existing Google Cloud project by
     clicking **Add Firebase to Google Cloud project** (at bottom of page).
     In the first step of the workflow, start entering the **project name** of
     the existing project, and then select the project from the displayed list.

   Complete the remaining steps of the on-screen workflow to create a Firebase
   project. Note that when prompted, you do ***not*** need to set up
   Google Analytics to use the Firebase AI Logic SDKs.

   <br />

   <br />

2. In the Firebase console, go to **AI Services** \>
   [**AI Logic**](https://console.firebase.google.com/project/_/ailogic/?useAutoProject=true).

3. Click **Get started** to launch a guided workflow that helps you set up the
   [required APIs](https://firebase.google.com/docs/ai-logic/faq-and-troubleshooting#required-apis)
   and resources for your project.

4. Set up your project to use a "Gemini API" provider.

   **We recommend getting started using the Gemini Developer API.**
   At any point, you can always
   [set up the Vertex AI Gemini API](https://console.firebase.google.com/project/_/ailogic?openVertexAiOnboarding=true)
   (and its requirement for billing).

   For the Gemini Developer API, the console will enable the required
   APIs and create a Gemini API key in your project.

   *Do **not** add this Gemini API key into your app's codebase.*
   [Learn more.](https://firebase.google.com/docs/ai-logic/faq-and-troubleshooting#add-gemini-api-key-to-codebase)
5. If prompted in the console's workflow, follow the on-screen instructions to
   register your app and connect it to Firebase.

6. Continue to the next step in this guide to add the SDK to your app.

> [!IMPORTANT]
> **Important:** To help secure against abuse of the Gemini API, it's ***critical*** that you [set up Firebase App Check](https://firebase.google.com/docs/ai-logic/app-check) as early as possible. You should enable and enforce App Check *before* you commit your app to a publicly available source code control system, share your app, or make your app publicly available.

## **Step 2**: Add the SDK

With your Firebase project set up and your app connected to Firebase
(see previous step), you can now add the Firebase AI Logic SDK to your app.

### Swift

Use Swift Package Manager to install and manage Firebase dependencies.

> [!NOTE]
> **Note:** Visit [our installation guide](https://firebase.google.com/docs/ios/installation-methods) to learn about the different ways you can add Firebase SDKs to your Apple project.

The Firebase AI Logic library provides access to the APIs for interacting
with Gemini models. The library is included as part of the
Firebase SDK for Apple platforms (`firebase-ios-sdk`).

If you're already using Firebase, then make sure your Firebase package is
v12.5.0 or later.

1. In Xcode, with your app project open, navigate to
   **File \> Add Package Dependencies**.

2. When prompted, add the Firebase Apple platforms SDK repository:

       https://github.com/firebase/firebase-ios-sdk

3. Select the latest SDK version.

4. Select the **`FirebaseAILogic`** library.

When finished, Xcode will automatically begin resolving and downloading your
dependencies in the background.

### Kotlin

The Firebase AI Logic SDK for Android (`firebase-ai`) provides
access to the APIs for interacting with Gemini models.

In your **module (app-level) Gradle file**
(like `<project>/\<app-module>/build.gradle.kts`),
add the dependency for the Firebase AI Logic library for Android.
We recommend using the
[Firebase Android BoM](https://firebase.google.com/docs/android/learn-more#bom)
to control library versioning.

```groovy
dependencies {
  // ... other androidx dependencies

  // Import the BoM for the Firebase platform
  implementation(platform("com.google.firebase:firebase-bom:34.13.0"))

  // Add the dependency for the Firebase AI Logic library
  // When using the BoM, you don't specify versions in Firebase library dependencies
  implementation("com.google.firebase:firebase-ai")
}
```

By using the [Firebase Android BoM](https://firebase.google.com/docs/android/learn-more#bom),
your app will always use compatible versions of Firebase Android libraries.


*(Alternative)*
Add Firebase library dependencies *without* using the BoM

<br />

If you choose not to use the Firebase BoM, you must specify each
Firebase library version in its dependency line.

**Note that if you use *multiple* Firebase libraries in your app, we
strongly recommend using the BoM to manage library versions, which
ensures that all versions are compatible.**

```groovy
dependencies {
  // Add the dependency for the Firebase AI Logic library
  // When NOT using the BoM, you must specify versions in Firebase library dependencies
  implementation("com.google.firebase:firebase-ai:17.12.0")
}
```

<br />


<br />

### Java

The Firebase AI Logic SDK for Android (`firebase-ai`) provides
access to the APIs for interacting with Gemini models.

In your **module (app-level) Gradle file**
(like `<project>/\<app-module>/build.gradle.kts`),
add the dependency for the Firebase AI Logic library for Android.
We recommend using the
[Firebase Android BoM](https://firebase.google.com/docs/android/learn-more#bom)
to control library versioning.

For Java, you need to add two additional libraries.

```groovy
dependencies {
  // ... other androidx dependencies

  // Import the BoM for the Firebase platform
  implementation(platform("com.google.firebase:firebase-bom:34.13.0"))

  // Add the dependency for the Firebase AI Logic library
  // When using the BoM, you don't specify versions in Firebase library dependencies
  implementation("com.google.firebase:firebase-ai")

  // Required for one-shot operations (to use `ListenableFuture` from Guava Android)
  implementation("com.google.guava:guava:31.0.1-android")

  // Required for streaming operations (to use `Publisher` from Reactive Streams)
  implementation("org.reactivestreams:reactive-streams:1.0.4")
}
```

By using the [Firebase Android BoM](https://firebase.google.com/docs/android/learn-more#bom),
your app will always use compatible versions of Firebase Android libraries.


*(Alternative)*
Add Firebase library dependencies *without* using the BoM

<br />

If you choose not to use the Firebase BoM, you must specify each
Firebase library version in its dependency line.

**Note that if you use *multiple* Firebase libraries in your app, we
strongly recommend using the BoM to manage library versions, which
ensures that all versions are compatible.**

```groovy
dependencies {
  // Add the dependency for the Firebase AI Logic library
  // When NOT using the BoM, you must specify versions in Firebase library dependencies
  implementation("com.google.firebase:firebase-ai:17.12.0")
}
```

<br />


<br />

### Web

The Firebase AI Logic library provides access to the APIs for interacting
with Gemini models. The library is included as part of the
Firebase JavaScript SDK for Web.

1. Install the Firebase JS SDK for Web using npm:

       npm install firebase

2. Initialize Firebase in your app:

       import { initializeApp } from "firebase/app";

       // TODO(developer) Replace the following with your app's Firebase configuration
       // See: https://firebase.google.com/docs/web/learn-more#config-object
       const firebaseConfig = {
         // ...
       };

       // Initialize FirebaseApp
       const firebaseApp = initializeApp(firebaseConfig);

### Dart

The Firebase AI Logic plugin for Flutter (`firebase_ai`) provides
access to the APIs for interacting with Gemini models.

1. From your Flutter project directory, run the following command to
   install the core plugin and the Firebase AI Logic plugin:

       flutter pub add firebase_core firebase_ai

2. In your `lib/main.dart` file, import the Firebase core plugin, the
   Firebase AI Logic plugin, and the configuration file you generated
   earlier:

       import 'package:firebase_core/firebase_core.dart';
       import 'package:firebase_ai/firebase_ai.dart';
       import 'firebase_options.dart';

3. Also in your `lib/main.dart` file, initialize Firebase using the
   `DefaultFirebaseOptions` object exported by the configuration file:

       await Firebase.initializeApp(
         options: DefaultFirebaseOptions.currentPlatform,
       );

4. Rebuild your Flutter application:

       flutter run

### Unity

1. Download the [Firebase Unity SDK](https://firebase.google.com/download/unity), then extract the SDK somewhere
   convenient.

   The Firebase Unity SDK is not platform-specific.
2. In your open Unity project, navigate to
   **Assets** \> **Import Package** \> **Custom Package**.

3. From the extracted SDK, select the `FirebaseAI` package.

4. In the *Import Unity Package* window, click **Import**.

5. Back in the Firebase console, in the setup workflow, click **Next**.

## **Step 3**: Initialize the service and create a model instance


|---|
| *Click your Gemini API provider to view provider-specific content and code on this page.* <button value="dev" default="">Gemini Developer API</button> <button value="vertex">Vertex AI Gemini API</button> |

<br />

Before sending a prompt to a Gemini model,
initialize the service for your chosen API provider and create a
`GenerativeModel` instance.

### Swift


    import FirebaseAILogic

    // Initialize the Gemini Developer API backend service
    let ai = FirebaseAI.firebaseAI(backend: .googleAI())

    // Create a `GenerativeModel` instance with a model that supports your use case
    let model = ai.generativeModel(modelName: "gemini-3.5-flash")

### Kotlin


    // Initialize the Gemini Developer API backend service
    // Create a `GenerativeModel` instance with a model that supports your use case
    val model = Firebase.ai(backend = GenerativeBackend.googleAI())
                            .generativeModel("gemini-3.5-flash")

### Java


    // Initialize the Gemini Developer API backend service
    // Create a `GenerativeModel` instance with a model that supports your use case
    GenerativeModel ai = FirebaseAI.getInstance(GenerativeBackend.googleAI())
            .generativeModel("gemini-3.5-flash");

    // Use the GenerativeModelFutures Java compatibility layer which offers
    // support for ListenableFuture and Publisher APIs
    GenerativeModelFutures model = GenerativeModelFutures.from(ai);

### Web


    import { initializeApp } from "firebase/app";
    import { getAI, getGenerativeModel, GoogleAIBackend } from "firebase/ai";

    // TODO(developer) Replace the following with your app's Firebase configuration
    // See: https://firebase.google.com/docs/web/learn-more#config-object
    const firebaseConfig = {
      // ...
    };

    // Initialize FirebaseApp
    const firebaseApp = initializeApp(firebaseConfig);

    // Initialize the Gemini Developer API backend service
    const ai = getAI(firebaseApp, { backend: new GoogleAIBackend() });
    // Create a `GenerativeModel` instance with a model that supports your use case
    const model = getGenerativeModel(ai, { model: "gemini-3.5-flash" });

### Dart


    import 'package:firebase_ai/firebase_ai.dart';
    import 'package:firebase_core/firebase_core.dart';
    import 'firebase_options.dart';

    // Initialize FirebaseApp
    await Firebase.initializeApp(
      options: DefaultFirebaseOptions.currentPlatform,
    );

    // Initialize the Gemini Developer API backend service
    // Create a `GenerativeModel` instance with a model that supports your use case
    final model =
    FirebaseAI.googleAI().generativeModel(model: 'gemini-3.5-flash');

### Unity


    using Firebase;
    using Firebase.AI;

    // Initialize the Gemini Developer API backend service
    var ai = FirebaseAI.GetInstance(FirebaseAI.Backend.GoogleAI());

    // Create a `GenerativeModel` instance with a model that supports your use case
    var model = ai.GetGenerativeModel(modelName: "gemini-3.5-flash");

Note that **depending on the capability you're using, you might not always
create a `GenerativeModel` instance** . To
[stream input and output using the Gemini Live API](https://firebase.google.com/docs/ai-logic/live-api),
create a `LiveModel` instance.

Also, after you finish this getting started guide, learn how to choose a
[model](https://firebase.google.com/docs/ai-logic/models) for your use case and app.

> [!IMPORTANT]
> **Important:** Before going to production, we strongly recommend implementing Firebase Remote Config so that you can [remotely change the model name used in your app](https://firebase.google.com/docs/ai-logic/change-model-name-remotely).

## **Step 4**: Send a prompt request to a model

You're now set up to send a prompt request to a Gemini model.

You can use `generateContent()` to generate text from a prompt that contains
text:

### Swift


    import FirebaseAILogic

    // Initialize the Gemini Developer API backend service
    let ai = FirebaseAI.firebaseAI(backend: .googleAI())

    // Create a `GenerativeModel` instance with a model that supports your use case
    let model = ai.generativeModel(modelName: "gemini-3.5-flash")

    // Provide a prompt that contains text
    let prompt = "Write a story about a magic backpack."
    // To generate text output, call generateContent with the text input
    let response = try await model.generateContent(prompt)
    print(response.text ?? "No text in response.")

### Kotlin

^*For Kotlin, the methods in this SDK are suspend functions and need to be called
from a [Coroutine scope](https://developer.android.com/kotlin/coroutines).*^


    // Initialize the Gemini Developer API backend service
    // Create a `GenerativeModel` instance with a model that supports your use case
    val model = Firebase.ai(backend = GenerativeBackend.googleAI())
                            .generativeModel("gemini-3.5-flash")

    // Provide a prompt that contains text
    val prompt = "Write a story about a magic backpack."
    // To generate text output, call generateContent with the text input
    val response = model.generateContent(prompt)
    print(response.text)

### Java

^*For Java, the methods in this SDK return a
[`ListenableFuture`](https://developer.android.com/guide/background/asynchronous/listenablefuture).*^


    // Initialize the Gemini Developer API backend service
    // Create a `GenerativeModel` instance with a model that supports your use case
    GenerativeModel ai = FirebaseAI.getInstance(GenerativeBackend.googleAI())
            .generativeModel("gemini-3.5-flash");

    // Use the GenerativeModelFutures Java compatibility layer which offers
    // support for ListenableFuture and Publisher APIs
    GenerativeModelFutures model = GenerativeModelFutures.from(ai);

    // Provide a prompt that contains text
    Content prompt = new Content.Builder()
    .addText("Write a story about a magic backpack.")
    .build();
    // To generate text output, call generateContent with the text input
    ListenableFuture\<GenerateContentResponse\> response = model.generateContent(prompt);
    Futures.addCallback(response, new FutureCallback\<GenerateContentResponse\>() {
    @Override
    public void onSuccess(GenerateContentResponse result) {
    String resultText = result.getText();
    System.out.println(resultText);
    }
    @Override
    public void onFailure(Throwable t) {
    t.printStackTrace();
    }
    }, executor);

### Web


    import { initializeApp } from "firebase/app";
    import { getAI, getGenerativeModel, GoogleAIBackend } from "firebase/ai";

    // TODO(developer) Replace the following with your app's Firebase configuration
    // See: https://firebase.google.com/docs/web/learn-more#config-object
    const firebaseConfig = {
      // ...
    };

    // Initialize FirebaseApp
    const firebaseApp = initializeApp(firebaseConfig);

    // Initialize the Gemini Developer API backend service
    const ai = getAI(firebaseApp, { backend: new GoogleAIBackend() });
    // Create a `GenerativeModel` instance with a model that supports your use case
    const model = getGenerativeModel(ai, { model: "gemini-3.5-flash" });

    // Wrap in an async function so you can use await
    async function run() {
    // Provide a prompt that contains text
    const prompt = "Write a story about a magic backpack."
    // To generate text output, call generateContent with the text input
    const result = await model.generateContent(prompt);
    const response = result.response;
    const text = response.text();
    console.log(text);
    }
    run();

### Dart


    import 'package:firebase_ai/firebase_ai.dart';
    import 'package:firebase_core/firebase_core.dart';
    import 'firebase_options.dart';

    // Initialize FirebaseApp
    await Firebase.initializeApp(
      options: DefaultFirebaseOptions.currentPlatform,
    );

    // Initialize the Gemini Developer API backend service
    // Create a `GenerativeModel` instance with a model that supports your use case
    final model =
    FirebaseAI.googleAI().generativeModel(model: 'gemini-3.5-flash');

    // Provide a prompt that contains text
    final prompt = [Content.text('Write a story about a magic backpack.')];
    // To generate text output, call generateContent with the text input
    final response = await model.generateContent(prompt);
    print(response.text);

### Unity


    using Firebase;
    using Firebase.AI;

    // Initialize the Gemini Developer API backend service
    var ai = FirebaseAI.GetInstance(FirebaseAI.Backend.GoogleAI());

    // Create a `GenerativeModel` instance with a model that supports your use case
    var model = ai.GetGenerativeModel(modelName: "gemini-3.5-flash");

    // Provide a prompt that contains text
    var prompt = "Write a story about a magic backpack.";
    // To generate text output, call GenerateContentAsync with the text input
    var response = await model.GenerateContentAsync(prompt);
    UnityEngine.Debug.Log(response.Text ?? "No text in response.");

> [!NOTE]
> The Gemini API can also **stream responses** for faster interactions, as well as handle **multimodal prompts** that include content like images, video, audio, and PDFs. Later on this page, find links to guides for [various capabilities](https://firebase.google.com/docs/ai-logic/get-started#try-capabilities-of-gemini-api) of the Gemini API.

## What else can you do?


#### Learn more about the supported models

Learn about the [models available for various use cases](https://firebase.google.com/docs/ai-logic/models) and their [quotas](https://firebase.google.com/docs/ai-logic/quotas) and [pricing](https://firebase.google.com/docs/ai-logic/pricing).

<br />


#### Try out other capabilities

<br />

- Learn more about generating text from [text-only prompts](https://firebase.google.com/docs/ai-logic/generate-text), including how to stream the response.
- Generate text by prompting with various file types, like [images](https://firebase.google.com/docs/ai-logic/analyze-images), [PDFs](https://firebase.google.com/docs/ai-logic/analyze-documents), [video](https://firebase.google.com/docs/ai-logic/analyze-video), and [audio](https://firebase.google.com/docs/ai-logic/analyze-audio).
- Build [multi-turn conversations (chat)](https://firebase.google.com/docs/ai-logic/chat).
- [Generate structured output (like JSON)](https://firebase.google.com/docs/ai-logic/generate-structured-output) from both text and multimodal prompts.
- [Generate and edit images](https://firebase.google.com/docs/ai-logic/generate-images-gemini) from both text and multimodal prompts.
- [Stream input and output](https://firebase.google.com/docs/ai-logic/live-api) (including audio) using the Gemini Live API.
- Use tools (like [function calling](https://firebase.google.com/docs/ai-logic/function-calling) and [grounding with Google Search](https://firebase.google.com/docs/ai-logic/grounding-google-search)) to connect a Gemini model to other parts of your app and external systems and information.


#### Learn how to control content generation

- [Understand prompt design](https://firebase.google.com/docs/ai-logic/prompt-design), including best practices, strategies, and example prompts.
- [Configure model parameters](https://firebase.google.com/docs/ai-logic/model-parameters) like max output tokens, the probability of repeated output tokens, etc.
- [Use safety settings](https://firebase.google.com/docs/ai-logic/safety-settings) to adjust the likelihood of getting responses that may be considered harmful.

You can also experiment with prompts and model configurations and even get a generated code snippet using [Google AI Studio](https://aistudio.google.com).

<br />

<br />

[Give feedback
about your experience with Firebase AI Logic](https://firebase.google.com/docs/ai-logic/feedback)

<br />

# PillboxView

**Note**: A full version and more complete has been moved to the [DocC Docs](https://docs.awesomeplayer.tech/documentation/pillboxview)

**A small pill that presents a view on an asynchronous on-going task, the state of an asynchronous task, or instant task**

## Overview

PillboxView shows a small bubble, pill looking rounded box that slides in from the top of the screen. You most likely have seen this throughout iOS when the ringer state is changed, Airpods are connected and when you copy your Discord ID, among others. This provides users with assurance that things are happening behind the works and helps bring safely reporting background proccesses to the main UI.

![image](https://user-images.githubusercontent.com/70717139/156946158-36c03396-8a16-4abc-a246-405bb89f467b.png)

![image](https://user-images.githubusercontent.com/70717139/156946162-c8daa03f-418b-46a7-aabd-d6937431c56d.png)

![image](https://user-images.githubusercontent.com/70717139/156946164-2b4c537e-1501-4121-9a61-ccefdcc97091.png)

## Topics

### Essentials

- class [PillView](https://github.com/Awesomeplayer165/PillboxView/wiki/PillView)
  - A UIView to display two forms of dynamic content based on the conditions or needs of a developer.
- enum `PillShowType`
  - Indicates the type of information that the [PillView](https://github.com/Awesomeplayer165/PillboxView/wiki/PillView) is showing.

### Asynchronous Tasking

- func `showTask(message: String, vcView: UIView)`
  - Starts the acknowledgement of the asynchronous task to the main UI
- func `completedTask(state: Bool, completionHandler: (() -> Void)?)`
  - Shows the result of your asynchronous task as a positive or negative

### Instant Erring

- func `showError(message: String, vcView: UIView)`
  - Starts the acknowledgement of the error of an instant task to the main UI.

### Visual Transitions
- func `reveal(animated: Bool, completionHandler: (() -> Void)?)`
  - Hides the `pillView` to the top of the screen.
- func `dismiss(animated: Bool, completionHandler: (() -> Void)?)`
  - Hides the `pillView` to the top of the screen.

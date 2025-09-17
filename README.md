# **Mad Libs Generator 📖**

## **Problem Statement**

Create a dynamic Android application using **Java** that acts as a Mad Libs generator. Your app will present the user with a choice of three different Mad Lib stories. The user will provide a series of words, and the app will use those words to populate and display the completed Mad Lib story.

The primary challenge of this assignment is to manage the entire application flow on a **single screen**. You will need to make certain UI elements appear and disappear as the user progresses through the app, effectively transforming the screen from a story selection view to an input view and finally to a story display view, all within one Activity.

## **Learning Objectives**

This assignment is designed to reinforce your understanding of:

* **User Interface (UI) Management**: Creating a user-friendly interface using various Android widgets. Your main task will be to dynamically control the visibility of these widgets to guide the user through the app's various stages without leaving the screen.  
* **Input and Output**: Capturing text input from the user using EditText and displaying dynamic content in a TextView.  
* **String Manipulation**: Concatenating strings to assemble the final Mad Lib story from the user's input.  
* **Code Reusability**: Designing your layouts and code in a way that allows the application to be used repeatedly without restarting.  
* **Randomization**: Implementing a feature that randomly selects one of the stories after the user has provided their words.

## **Requirements**

1. **User Interface (UI)**:  
   * The app must have a clean, intuitive UI on a **single screen**.  
   * The initial view should allow the user to select from **three different Mad Lib stories**.  
   * For each Mad Lib, you must prompt the user for **at least eight inputs**.  
   * A Button should be available to "Generate" the Mad Lib story.  
   * Once generated, the completed story should be displayed in a TextView.  
   * Provide a way for the user to return to the beginning to generate another story without restarting the app.  
2. **Functionality**:  
   * When the user selects a story and provides all inputs, clicking the "Generate" button should display the completed Mad Lib.  
   * The app must be reusable. After a story is generated, the user should be able to select a different story and generate a new one.  
   * Implement an "I'm Feeling Lucky" or "Random Story" option. This will ask the user for their inputs first, and then the app will randomly choose one of the three stories to populate with those inputs.  
3. **Code and Project Structure**:  
   * All code must be written in **Java**. No Kotlin.  
   * You **must manage the UI visibility** to transition between the different stages of the application. Explore the different ways you can hide and show views.  
   * Comment your code thoroughly, especially for any UI manipulations or logic that is not immediately obvious.  
   * If you use a pre-existing Mad Lib story from a source, you **must** include a comment in your code citing the source.  
   * Organize your project files logically within Android Studio.

## **Example UI Flow**

1. **Initial Screen**: The user sees options to choose one of three Mad Libs or a "Random" option.  
2. **Input Screen**: After a choice is made, the story selection options are hidden. At least eight EditText fields with appropriate labels or hints (e.g., "Enter a Noun," "Enter an Adjective") are made visible. A "Generate" button is present.  
3. **Output Screen**: After the user enters all words and taps "Generate," the EditText fields and the "Generate" button are hidden. The completed story is displayed in a large TextView. A "Start Over" or "New Mad Lib" button is made visible to reset the UI.

## **Grading Rubric**

| Category | Weight | Description |
| :---- | :---- | :---- |
| **User Interface (UI) Management** | 40% | Is the UI intuitive and easy to use? Do elements appear and disappear correctly to guide the user through the app's stages on a single screen? |
| **Input & Output** | 30% | Does the app successfully capture user input and display the generated story? Is there a minimum of three stories with at least eight inputs each? |
| **Randomization Feature** | 15% | Is the "Random Story" option implemented and functional? |
| **Code Quality & Comments** | 15% | Is the code well-structured, logical, and easy to read? Are comments used effectively to explain complex parts of the code? |


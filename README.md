
# Exercise 1: Hello World – Display a Message Box

## Aim
To create a simple UiPath workflow that displays a "Hello World" message box.

## Algorithm
1. Start UiPath Studio.
2. Create a new Blank Process project.
3. Add a `Message Box` activity inside the Main Sequence.
4. Set the Text property to `"Hello World"`.
5. Run the workflow to display the message box.
6. Stop.

## Procedure
1. Open **UiPath Studio** and click **Process** under New Project.
2. Name the project `Ex01_HelloWorld` and click **Create**.
3. In the **Activities** panel, search for **Message Box**.
4. Drag and drop the **Message Box** activity into `Main.xaml`.
5. In the **Text** field, enter `"Hello World"`.
6. Execute the workflow using `Ctrl + F6`.

## Expression / Code
```vb
"Hello World"
```

## Output
A pop-up dialog box appears displaying:
```text
Hello World
```

## Result
Thus, the UiPath workflow to display a "Hello World" message box was created and executed successfully.

# Assignment-2.1
WinForms GUI Component Showcase – TrackBar, ComboBox, PictureBox, ProgressBar, NumericUpDown
Assignment 2.1 – Customized GUI Components
GUI components allow users to interact with an application more intuitively and visually. For this assignment, I created five customized GUI components, each with its own purpose, customized properties, and code behind logic. These components improve the overall user experience by making the interface more interactive, responsive, and easy to understand.
1. TrackBar (Slider)
The TrackBar allows the user to adjust a numeric value by sliding a thumb along a bar.
Customizations
•	Minimum: 0
•	Maximum: 100
•	Tick Frequency: 5
•	Orientation: Horizontal
•	Live label updates
Code Behind Behavior
The ValueChanged event updates a label in real time and triggers recalculations in the app.
Example Use
Adjust temperature, brightness, or simulation of intensity.
2. ComboBox
The ComboBox provides a dropdown list of predefined options.
Customizations
•	Style: DropDownList
•	Items loaded dynamically from an array
•	Default selection set on form load
Code Behind Behavior
The SelectedIndexChanged event updates the UI based on the selected mode.
Example Use
Selecting a mode such as Basic, Advanced, or Developer Mode.
3. PictureBox
The PictureBox displays images that change based on user actions.
Customizations
•	SizeMode = Zoom for clean scaling
•	BorderStyle = FixedSingle
•	Dynamic image swapping at runtime
Code Behind Behavior
The PictureBox updates automatically when the user changes a setting, providing visual feedback.
Example Use
Displaying weather icons (sun, cloud, rain, storm).
4. ProgressBar
The ProgressBar visually represents progress toward a goal.
Customizations
•	Minimum: 0
•	Maximum: 100
•	Step: 10
•	Smooth style enabled
Code Behind Behavior
The ProgressBar updates through loops or user actions, showing completion percentage.
Example Use
Habit completion or simulation progress.
5. NumericUpDown
The NumericUpDown control allows precise numeric input using arrow buttons.
Customizations
•	Minimum: 0
•	Maximum: 500
•	Increment: 5
•	Decimal Places: 0
Code Behind Behavior
When the user changes the value, the app recalculates totals or updates stats.
Example Use
Logging water intake, steps, or sleep hours.
Summary
Each of these five GUI components is fully customized and includes code behind logic that responds to user interaction. Together, they create a clean, intuitive, and interactive user interface that enhances the overall user experience. This assignment reinforced how GUI components transform a simple program into a more engaging and user-friendly application.
References:
Microsoft. (n.d.). TrackBar class (Windows Forms). Microsoft Learn. https://learn.microsoft.com/dotnet/api/system.windows.forms.trackbar (learn.microsoft.com in Bing)
Microsoft. (n.d.). ComboBox Class (Windows Forms). Microsoft Learn. https://learn.microsoft.com/dotnet/api/system.windows.forms.combobox (learn.microsoft.com in Bing)
Microsoft. (n.d.). PictureBox Class (Windows Forms). Microsoft Learn. https://learn.microsoft.com/dotnet/api/system.windows.forms.picturebox (learn.microsoft.com in Bing)
Microsoft. (n.d.). ProgressBar class (Windows Forms). Microsoft Learn. https://learn.microsoft.com/dotnet/api/system.windows.forms.progressbar (learn.microsoft.com in Bing)
Microsoft. (n.d.). NumericUpDown Class (Windows Forms). Microsoft Learn. https://learn.microsoft.com/dotnet/api/system.windows.forms.numericupdown (learn.microsoft.com in Bing)
Microsoft. (n.d.). Windows Forms documentation. Microsoft Learn. https://learn.microsoft.com/dotnet/desktop/winforms/ (learn.microsoft.com in Bing)
Sharp, J. (2022). Microsoft Visual C# Step by Step (10th ed.). Microsoft Press.
Freeman, A., & Jones, D. (2021). Pro C# 9 with .NET 5. Apress.








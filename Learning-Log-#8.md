Link to pages:
- https://s1h2a3-art.github.io/Front-End-Web/Midterm/Pages/Project_Pages/Aristotle_vs_Giant_Robot_Octopuses/index.html?project=Aristotle%20vs%20Giant%20Robot%20Octopuses
- https://s1h2a3-art.github.io/Front-End-Web/Midterm/Pages/Project_Pages/Zero_Gravity_Theatre:_The_Brothers_Karamazov/index.html?project=Zero%20Gravity%20Theatre%3A%20The%20Brothers%20Karamazov
- https://s1h2a3-art.github.io/Front-End-Web/Midterm/Pages/Project_Pages/One_Thousand_Years_Dawn/index.html?project=One%20Thousand%20Years%20Dawn
- https://s1h2a3-art.github.io/Front-End-Web/Midterm/Pages/Project_Pages/Self_Portrait/index.html?project=Self%20Portrait
- https://s1h2a3-art.github.io/Front-End-Web/Midterm/Pages/Project_Pages/Solar_System/index.html?project=Solar%20System
- https://s1h2a3-art.github.io/Front-End-Web/Midterm/Pages/Project_Pages/Random_Planet_Destruction_Simulator/index.html?project=Random%20Planet%20Destruction%20Simulator


This week, I restructured my files for better readability: 

<img width="195" height="329" alt="Screenshot 2025-11-06 at 15 52 18" src="https://github.com/user-attachments/assets/99c31a2b-2c6e-4103-b2dc-79b0b58d490b" />

Then, I thought of ways to standardize and simplify the procedure of implementing a new project page. The strategy is to use DOMs to simplify what usually takes multiple HTML elements into one universal tag with its simple attributes and innerText elements. All the DOM code is stored in a single JS file(https://github.com/S1H2A3-art/Front-End-Web/blob/main/Midterm/Pages/Project_Pages/DOM.js) to ensure that the DOM classes can be universally accessible by importing this one file. The DOM classes that I figured to be useful were: a control instructor(which automatically turns the string attribute of instructions(Left: press left arrow key, Right: press Right arrow key,...) into a table: 

<img width="1001" height="114" alt="Screenshot 2025-11-06 at 15 58 14" src="https://github.com/user-attachments/assets/3b3a16ab-97df-4b25-86bc-898e312950a9" />

If the attribute is empty, the control-instruction object will automatically only display necessary information regarding how to pause/resume the code if it's triggered by a key:

<img width="1352" height="844" alt="Screenshot 2025-11-06 at 16 11 42" src="https://github.com/user-attachments/assets/1025e4f6-a256-40f0-b22f-a5f58b5050f6" />

If the attribute is "hide", the control-instruction object will be hidden.

The process of integrating these different conditions involved finding exceptions in the pages that wouldn't work well with the code(a page where I want to show the control instructions on the sketch, but not in a table, etc.), and trying to address these exceptions with maximum automation and minimum variables that need to be specified for each page.

Some other DOM classes include: space(which controls the amount of white space between other elements), separator(draws a line to separate two elements), paragraph(skips to the next line to start a new paragraph and applies proper indentation), excerpt(applies the format of excerpts), citation list(creates a list of citations), and citation(applies the format of citation).

Finally, I rewrote some of the project_pages using these DOMs:

<img width="795" height="679" alt="Screenshot 2025-11-06 at 16 14 29" src="https://github.com/user-attachments/assets/4d1f40bb-144b-4259-b92b-b34887636e13" />




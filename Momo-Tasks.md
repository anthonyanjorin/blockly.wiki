# Create your school timetable

* Open <Your School> and enter in subjects, teachers, and offerings.  Understand how `Ctrl+Space` prompts for valid options.  You can always undo any actions via `Ctrl+Z`:
  
  <img width="1133" alt="image" src="https://github.com/user-attachments/assets/0366c882-923e-42ca-8aa5-4755b651868c" />

* Understand how the visualisation works, how to select elements in the editor, right-click and choose `Pedantic Visualise`. Also try to click on elements in the visualisation and see how the editor navigates to and selects them.

* Now create a timetable for at least two classes at your school:
  
  <img width="500" alt="image" src="https://github.com/user-attachments/assets/60a03853-602c-4b2d-95ff-76403ee60c3c" />

* Experiment a bit with selections and visualisations to understand the underlying structure of the document.

# Your very first pattern

* Open `0: Very simple patterns` and take a look at your first pattern `AnyTeacher`:
  
  <img width="983" alt="image" src="https://github.com/user-attachments/assets/eea78acd-ddab-4f82-b586-242877d00c18" />

* Understand what the pattern matches for, how to run the pattern matcher, and how to visualise the pre-match and found matches:
  
  <img width="343" alt="image" src="https://github.com/user-attachments/assets/ede94d8c-0776-4112-b065-5a8539ff1061" />

* Note how elements in the visualisation can always be used to navigate to the respective elements in the editor.

# Create your own patterns

* Analogously to `AnyTeacher`, complete the patterns for `AnySubject` and `AnyClass`.  Run the pattern matcher and check the results.  Do they make sense for you?

# Understanding links in patterns

* Open `1: Simple patterns` and take a look at `AllSubjectsOfAClass`.  Try to understand what the pattern matches for.  Take a look at the visualisation, then at the pattern in the editor.  Note how the objects in the pattern are connected via links.  Run the pattern matcher and click on the matched elements to inspect the respective parts of the timetable.

* Try to complete `AllTeachersOfAClass` so it matches all teachers of a class.  It should be very similar to `AllSubjectsOfAClass`.

* Something is wrong with `MoreThanOneClassSharingSameTeacher`...  Can you fix it?  Hint: The classes should _share_ the same teacher.

* Something is also wrong with `SameDaySameBlockSameTeacherDifferentClass`.  Can you fix it?  Hint: You want the pattern to match for the same time slots, e.g., both taking up the first block of the same day.  

# More challenging patterns

* Take a look at `2: Intermediate patterns` and try to understand `SubjectTaughtByMoreThanOneTeacher`.  Take it for a spin and check the results.

* Now try to complete `TeacherForMoreThanOneSubject`.  Hint:  it should be quite similar to `SubjectTaughtByMoreThanOneTeacher`.

* `SubjectManyTimesADay` is supposed to match for subjects that appear multiple times on the same day.  Can you fix it?  Hint: you might have to add another `Slot`...

* `EnoughOfASubject` is supposed to match for subjects that appear on at least two different days _for the same class_.  Can you fix it?  Hint: You might have to add a specific week plan to stop the day plans from matching for different classes. 


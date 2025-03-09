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

# Negative patterns

* Open `3: Negation` and inspect the pattern `SubjectTaughtByOnlyOneTeacher`:
  
  <img width="245" alt="image" src="https://github.com/user-attachments/assets/a9538acd-a739-4a52-9226-70278597641a" />

* It has a so-called "negative" object: all other objects and links only match if the negative objects and links _cannot_ be matched.  Run the pattern matcher for this pattern and try to understand all matches.

* The pattern `RedundantTeacher` should only match for teachers that do not teach anything (have no "offerings").  Can you fix it by adding a negative object?

* The pattern `MissingTeacher` should match for all subjects for which there is no teacher (i.e., no offering).  Can you specify the pattern as required?

# Really challenging patterns

* Open `4: Advanced patterns` and take a look at `ClassWithMoreThanOneTeacherForSameSubject`:
  
  <img width="570" alt="image" src="https://github.com/user-attachments/assets/16dcebb4-b22d-4ac7-8ea8-c44574596978" />

* It uses a generic link `child<*>`.  This matches for any parent-child (contains) relationship regardless of the actual type of the link. The `<1>` vs. `<*>` forms of the link match for direct children and any transitive child (so grand children, great-grand children, etc.), respectively.

* In this particular pattern, it is used to ignore specific day plans, i.e., two slots are to be matched irrespective of if they're in the same day plan or not.

* Run the pattern matcher for this pattern and try to understand the results.

* Take a look at the pattern `BoredStudents`.  Similarly to `ClassWithMoreThanOneTeacherForSameSubject`, it uses a generic link `sibling1>`.  This link matches for two elements, which are side by side in the containing collection of their common parent. There are multiple variants:  `sibling1>` for a direct sibling to the right, `sibling<1` for a direct sibling to the left, `*` versions of these links for arbitrarily many hops left and right, and `<..>` for sibling(s) in _either_ direction:
  
  <img width="332" alt="image" src="https://github.com/user-attachments/assets/318f36f1-313e-4495-ae33-af455a60376f" />

* Take the pattern for a spin and try to understand what it matches for.

* The pattern `OverworkedTeacher` is supposed to match for teachers that teach for two consecutive slots without a break.  It seems to have lost all its links though; can you fix it?  Hint:  you'll need a `sibling1>` link for this.

* The pattern `ClassWithUntaughtSubject` should match for all classes that do not have a particular subject in their time plan.  Can you fix it?  Hint: you'll need a `child<*>` link for this.

* The pattern `SubjectOnTwoConsecutiveDays` should match for all subjects that are held on two consecutive days, e.g., Maths on Monday and Tuesday.  Can you fix it?






Attendance: Everyone is here (Ian, Chaitali, Mercy, Alanna, Colleen, Emma).

**Overview of project 2:**
Release planning: we have the use cases broken up over the weeks.
Ian: Would help to have the specific names of the uses cases in our planning.
Glossary: We have terms with references and a license.
Ian: Add a link to license in glossary.
Storyboard: We'll add an image file.
Ian: Do that. Do you know how to link to files? Can link to file within a repository. Do that.
MECCA: We're currently using arrows. Will add green highlights and notes.
Ian: Data in images should be persistent. Ex: Add an item; should show up in list of items. Make it flow/have continuity. Otherwise, looks okay. Would be preferable to have all mockups and storyboard on same image.
Use cases: Link to google doc.
Ian: That's fine. Can make whole project private. (Can do what we want to keep things private.)
Test cases: Link to codeshare. One for each case.
Ian: Might want more later for your own use. This is okay for now. Eventually, need to put this all into a project. Put in test folder. Link to those files in use cases. For now, this is fine.
MECCA: Just finishing formatting use cases.
Ian: For now, this is fine. Will have to push to repository eventually.
Ian: Make an image with everything on it for mock ups. Make an image with everything on it for storyboard. Keep individual pieces for later, but for now want one big image for each. 

**Project part 3:**
Ian: No meeting before project part 3. Talk about that now.
MECCA: Started on UML.
Ian: Review UML relationships. Make sure arrows are in the right direction, relationships are correct.
MECCA: Should we submit as a pdf?
Ian: Can be a png.
Ian: One comment: don't need obvious notes on UML. Prefer comments justifying design decisions, not explaining things. Ex: why does this data class inherit from another one, what this activity does. Methods are usually fairly self-explanatory.
Ian: Do you understand MVC? Need to separate classes into model, views, controllers (in UML).
- Models: Things that store data. Inventory, user.
- Views: Stuff that is being displayed. List views, etc. Activities.
- Controllers: Interfaces. Forces activity to have those methods.
Ian: On diagram, (you are) thinking of it as view, but has controller stuff inside of it. Triangle patterns of MVC emerge on diagram. Or at least MV.
Ian: Sometimes an activity will fill two roles, so won't have that "triangle". Think about what the activity is actually doing. Some are just looking at stuff. Some will be doing ex: setting things, updating. View + controller: mash up of activities. Model: List view. Adapter will be calling stuff like notify data set change.

**Any other questions?**
MECCA: Testing. How do we test ex: search when we don't know how to implement?
Ian: Think of it in terms of methods. Think of it high-level.
Ian: If you're really stuck on test, can leave it out, but explain why. Some can't do (just learned how to do user sees item on list today).
Ian: From the email Ian sent on testing: Not all tests will be really small. Some will be longer. Some more involved. Can test other things that are useful, such as people testing incorrect input. Then don't have to open up thing and run it every single time.
MECCA: First draft of UML. Will be lots more work to do.
Alanna: Someone should edit UML to be more consistent 
Ian: Tip about branches. Have master and then make own branch. What you can do: if someone pushes their branch to master, you can pull master into your branch, merge those, and then push your branch and then you don't have a huge change/merge to deal with.
Attendance: Everyone is here (Ian, Chaitali, Mercy, Alanna, Colleen, Emma).
<br><br>**Overview of project 2:**
<br>Release planning: we have the use cases broken up over the weeks.
<br>Ian: Would help to have the specific names of the uses cases in our planning.
<br>Glossary: We have terms with references and a license.
<br>Ian: Add a link to license in glossary.
<br>Storyboard: We'll add an image file.
<br>Ian: Do that. Do you know how to link to files? Can link to file within a repository. Do that.
<br>MECCA: We're currently using arrows. Will add green highlights and notes.
<br>Ian: Data in images should be persistent. Ex: Add an item; should show up in list of items. Make it flow/have continuity. Otherwise, looks okay. Would be preferable to have all mockups and storyboard on same image.
<br>Use cases: Link to google doc.
<br>Ian: That's fine. Can make whole project private. (Can do what we want to keep things private.)
<br>Test cases: Link to codeshare. One for each case.
<br>Ian: Might want more later for your own use. This is okay for now. Eventually, need to put this all into a project. Put in test folder. Link to those files in use cases. For now, this is fine.
<br>MECCA: Just finishing formatting use cases.
<br>Ian: For now, this is fine. Will have to push to repository eventually.
<br>Ian: Make an image with everything on it for mock ups. Make an image with everything on it for storyboard. Keep individual pieces for later, but for now want one big image for each. 
<br><br>**Project part 3:**
<br>Ian: No meeting before project part 3. Talk about that now.
<br>MECCA: Started on UML.
<br>Ian: Review UML relationships. Make sure arrows are in the right direction, relationships are correct.
<br>MECCA: Should we submit as a pdf?
<br>Ian: Can be a png.
<br>Ian: One comment: don't need obvious notes on UML. Prefer comments justifying design decisions, not explaining things. Ex: why does this data class inherit from another one, what this activity does. Methods are usually fairly self-explanatory.
<br>Ian: Do you understand MVC? Need to separate classes into model, views, controllers (in UML).
<ul><li>Models: Things that store data. Inventory, user.</li>
<li>Views: Stuff that is being displayed. List views, etc. Activities.</li>
<li>Controllers: Interfaces. Forces activity to have those methods.</li></ul>
<br>Ian: On diagram, (you are) thinking of it as view, but has controller stuff inside of it. Triangle patterns of MVC emerge on diagram. Or at least MV.
<br>Ian: Sometimes an activity will fill two roles, so won't have that "triangle". Think about what the activity is actually doing. Some are just looking at stuff. Some will be doing ex: setting things, updating. View + controller: mash up of activities. Model: List view. Adapter will be calling stuff like notify data set change.
<br><br>**Any other questions?**
<br>MECCA: Testing. How do we test ex: search when we don't know how to implement?
<br>Ian: Think of it in terms of methods. Think of it high-level.
<br>Ian: If you're really stuck on test, can leave it out, but explain why. Some can't do (just learned how to do user sees item on list today).
<br>Ian: From the email Ian sent on testing: Not all tests will be really small. Some will be longer. Some more involved. Can test other things that are useful, such as people testing incorrect input. Then don't have to open up thing and run it every single time.
<br>MECCA: First draft of UML. Will be lots more work to do.
<br>Alanna: Someone should edit UML to be more consistent 
<br>Ian: Tip about branches. Have master and then make own branch. What you can do: if someone pushes their branch to master, you can pull master into your branch, merge those, and then push your branch and then you don't have a huge change/merge to deal with.
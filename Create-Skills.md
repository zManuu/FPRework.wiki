# Create Skills
<br>
1. Add a Skill Entry to the <b>Database</b> (<i>server_skills</i> Table)<br>
2. Find the <b>init function</b> in the <a href="https://github.com/zManuu/FPRework/blob/master/src/main/java/de/manu/fprework/handler/SkillsHandler.java">SkillsHandler</a><br>
3. At the bottom of the init function, get the Skill by using <b>getSkill(ID)</b> with the ID of the Database Entry you created in Step 1.<br>
4. Set the Skill action by using <b>ServerSkill#setExecutor(Consumer<Player>)</b>
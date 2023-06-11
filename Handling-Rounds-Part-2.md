In the second part we will be looking at round promotion and round completion.

# 6. Point Table

See this [link]

# 7. Round Promotion

Once all the matches are over and points calculated, we need to promote the teams from each group into the next round. With easy manager this becomes easy. All you need to do is to select the teams and click some buttons. To do it, run,

    em.r promote <group num>

![r_promote](https://github.com/abin-raj/Easy-Manager/assets/36564427/bbcfa621-3e50-4fc2-8372-3ff2f31647af)

By default all teams from group will be shown with ⛔ mark. Once you click on the numbers corresponding to each team, the ✅ will appear across the team name and they will be selected for promotion. 

![r_promote_selected](https://github.com/abin-raj/Easy-Manager/assets/36564427/2c218195-b65c-43cd-a8e4-5cd7dab59a82)

Click on the submit button to save the promotion list. You can run this command multiple times to select/deselect teams for promotion. 

![r_promote_completed](https://github.com/abin-raj/Easy-Manager/assets/36564427/6ee57f80-3c9a-4ad3-90de-4a5690eb5441)

Once all groups are considered for promotion, run the next command to actually move the teams to next round and drop all the remaining teams.

# 8. Completion

/setroundstatus complete

em.r complete

# 9. Next round

repeat the steps for further rounds.





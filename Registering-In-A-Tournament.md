Here we look at how we can register in an ongoing tournament. We will try and register for the `Easy Manager Tourney` that we have created in the previous page. The details of the tourney created is as follows:

    Name         : Easy Manager Tourney
    Description  : Tourney hosted by EM sponsored by AKEF for all hardcore fans to prove their might
    Game         : BGMI
    Reg Type     : Discord
    Discord Regs : 0
    Insta ID     : akefofficial
    SS count     : 2
    SS Channel   : ss-verification
    SS Roles     : Easy Manager Tourney SS verified
    Total Rounds : 3
    Max Count    : 250
    Reg Channel  : team-registration
    Confirm chnl : confirmed-teams
    Tourney Role : Easy Manager Tourney

Since this tourney has Instagram SS verification enabled we have to complete it first before registering our team for the actual tourney. For tournaments not having the Instagram SS option, players can skip to team registration portion.

# 1. Instagram SS verification

For Instagram SS verification, players have to share screenshot from their Instagram following list for a particular Instagram ID/page. The details of which channel and how many screenshots can be found in the channel description for the `ss-verification` channel.

![ss_chnl_desc](https://github.com/abin-raj/Easy-Manager/assets/36564427/21a9c966-d8db-4cb5-99bd-05dbd07cbdfd)

From the description, it is clear that we have to get 2 (count) screenshots of Instagram profiles, following the `akefofficial` page. Upload it to the channel and type in the following before sending the screenshots :

    em.insta

![insta_ss_upload](https://github.com/abin-raj/Easy-Manager/assets/36564427/bbbb505d-2508-406b-998c-ad3ceff301ee)

On success, you will get the `Easy Manager Tourney SS verified` role that enables you to send messages in the `team-registration` channel. Additionally, the bot DMs you the registration message format, that you need to fill and paste in the 'team-registration' channel.

![insta_verified](https://github.com/abin-raj/Easy-Manager/assets/36564427/4f6d704e-66e9-4171-8542-c32ca2707667)

![ss_completion](https://github.com/abin-raj/Easy-Manager/assets/36564427/a217b3b4-341a-4021-ac04-1d883770d9e4)

On failure to recognise the Instagram screenshots, the following error message is shown.

![insta_not_follow](https://github.com/abin-raj/Easy-Manager/assets/36564427/cf6abbeb-00fa-40b8-b3f9-b1592f92b8bc)

**We have tested many scenarios and found our bot to handle most cases. In case a valid screenshot is not recognised by the bot, do let us know by sharing the screenshot and we will do the needful to make it more accurate.**

# 2. Team Registration

For successful team registration, the registering player (here after referred to as the team leader) will have to fill in and post the team details in a fixed format in the `team registration` channel. The format will be set by the event organisers. The format will usually be a sample set of the following message:

    Team Name: 
    Clan Name:
    Player 1 IGN: 
    Player 1 ID: 
    Player 2 IGN: 
    Player 2 ID:
    Player 3 IGN: 
    Player 3 ID: 
    Player 4 IGN: 
    Player 4 ID:
    @discord_tag_player1 @discord_tag_player2 @discord_tag_player3 @discord_tag_player4

On successful registration, team leader and the tagged players will get the `Easy Manager Tourney` role added to them. 

![tourney_reg](https://github.com/abin-raj/Easy-Manager/assets/36564427/3a50a9e4-b5e4-45ef-871b-814064e06e83)

The successful registration will be mentioned in the `confirmed-teams` channel.

![reg_success](https://github.com/abin-raj/Easy-Manager/assets/36564427/e8be86c7-2b34-400c-861d-102586567708)

The bot also DMs the registration details to the players.

![dm_reg_info](https://github.com/abin-raj/Easy-Manager/assets/36564427/28d946f4-f1f6-4b63-95e1-cfde3ff4c58a)


**NOTE: the bot sends DM to all tagged players on details related to IDP, slot list, etc. Hence it is advised to always tag the group players while registering for the event.**

If the message format is incorrect or if any of the details required for registering is missing, the bot will DM the player with the correct format.

![reg_error](https://github.com/abin-raj/Easy-Manager/assets/36564427/32687b9c-ea16-4723-9996-9d6d6b0bd85b)
![reg_format_dm](https://github.com/abin-raj/Easy-Manager/assets/36564427/e6ad2b00-e83c-4fbb-8ed3-06c46301919a)

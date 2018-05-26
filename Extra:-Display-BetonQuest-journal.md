Starting from version 1.5.8, you can allow players to view his journal at any time. Journal can be displayed on the scoreboard or on the sidebar of the backpack. Journal that the scoreboard and backpack sidebar space Limited, you need to reasonably control the number of player's journal.

The configuration file for this feature is located in the bqconversation.yml file. Here is the detailed configuration:

`journal:`

#Whether to enable this function

`enable: true`

#Display mode (inv backpack, sb scoreboard, both are displayed)

`default: both`

# If it is a backpack display, please set the text coordinates (task notes will add an extra page in the backpack sidebar)

`x: 6`

`y: 6`

# other text

`No_journal: '  No journal'`

`Journal: '  Journal'`
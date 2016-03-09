# Javascript games integration API

This Section if for the two methods needed by the javascript game integration: save_progress and get_progress. This functions will be used firstly by Guco, but in the future will be integrated with more games.

## save_progress

### Overview

This function stores user data for each game such as progress, preferences, scores etc... This function works in synergy with get_progress which can retrieve later (in other session for example) the data that save_progress stored.

### Description

A *post method* that stores a JSON data for each course section for each user.

### Parameters

* Json user data to be stored

### Returns

* Error array if any

### Example

      $.post("/javascript_api/save_progress",{progress{"player1_wins":game.player1_wins,"player2_wins":game.player2_wins},
        function(data)
        {
          console.log(data["error"])
        })

## get_progress

### Overview

This function retrieves the data previously stored by save_progress. It will usually be invoked when the game starts so all the progress is reestablished, the user preferences set, the previous scored displayed etc...

### Description

A *get method* that retrieves the data previously stored by the save_progress function. The data is returned in a JSON map format.

###Parameters

None

###Returns

* Json progress previously stored

* Error array if any

### Example

        $.get("/javascript_api/get_progress",
          function(data)
          {
            game.player1_wins=data["player1_wins"]
            game.player2_wins=data["player2_wins"]
          })

## unblock_achievement

*post method*

###Parameters

* Achievement id

###Returns

* Error array if any


## get_achievemnts

*get method*

###Parameters

* user id

###Returns

* Achievment list

* Error array if any

###Example
# Javascript games API

This Section describes the methods needed for the javascript games integration: [save_progress](#save_progress), [get_progress](#get_progress) and [unlock_achievement](#unlock_achievement). This methods will be used firstly by [Guco](http://f1lander.github.io/WirritosLearnCode/roboMision.html), but will be integrated with more games later.

## save_progress

### Overview

This method stores user data for each game such as progress, preferences, scores etc... It works in synergy with [get_progress](#get_progress) which can retrieve later (in other session for example) the data that [save_progress](#save_progress) stored.

### Description

A *post method* that stores a JSON data for each course section for each user.

### Parameters

* Json user data to be stored

### Returns

* Error array if any

### Example

      $.post("/javascript_api/save_progress",{progress{"score":1500,"favorite_color":"red","current_level":10},
        function(data)
        {
          console.log(data["errors"])
        })

## get_progress

### Overview

This method will usually be invoked when the game starts so all the progress is reestablished, the user preferences set, the previous scores displayed etc...

### Description

A *get method* that retrieves the data previously stored by the [save_progress](#save_progress) method. The data is returned in a JSON map format.

###Parameters

None

###Returns

* Json progress previously stored

* Error array if any

### Example

        $.get("/javascript_api/get_progress",
          function(data)
          {
            game.score=data["score"];
            game.favorite_color=data["favorite_color"];
            game.current_level=data["current_level"];
          })

## unlock_achievement

A *post method* that unlocks an achievement for the current user. The achievements will be previously defined in the Kusukin platform by the course creators.

###Parameters

* Achievement id

###Returns

* Error array if any

###Example

      $.post("/javascript_api/unblock_achievement",{achievement_id: 15},
        function(data)
        {
          console.log(data["errors"])
        })

# General purpose API

This API will be used by other apps such as websites or mobile apps to communicate with Kusukin. Coral will be first organization to use this API but other organizations may also use it in the future.

## get_achievements

### Overview

This method will be firstly used by a mobile app that is currently being developed by Coral. The app purpose is to take courses and see the achievements in a smartphone or tablet.

### Description

A *get method* that retrieves the and array of all the achievements unlocked by an user in a given course.

###Parameters

* **email** User's email

###Returns

* **achievements[]**

  * **id** Achievement's id

  * **name** Achievement's name

  * **description** Achievement's description

  * **icon** Achievement's icon image in the PNG format

###Example

        $.get("/javascript_api/get_achievements", {user_id: user_id},
          function(data)
          {
            game.achievements=data["achievements"]
          })

## get_course

### Description

A *get method* that retrieves data related to a given course.

###Parameters

* **course_id**: Course's numeric id provided by the Kusuk.in website web you create it.

###Returns

* **name** Course's name

* **description** Course's name

* **achievements[]**

  * **id** Achievement's id

  * **name** Achievement's name

  * **description** Achievement's description

  * **icon** Achievement's icon image in the PNG format

* **sections[]**

  * **id** Section's id

  * **name** Section's name

  * **video_url** Youtube's video link

  * **content** Section content in the Markdown format

###Example

        $.get("/javascript_api/get_course", {course_id: 8},
          function(data)
          {
            console.log(data[:name])
          })
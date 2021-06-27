{

  "entities": {

    "users" : {
      "byId" : {
        "7" : {
          "id" : 7,
          "userId" : 3,
          "email" : "bob@gmail.com",
          "name" : "Bob Dylan"
        },

        "2": {
          "id": 2,
          "userId": 12,
          "email": "summersaint@gmail.com",
          "name": "St Vincent"
        },

        "9": {
          "id": 9,
          "userId": 2,
          "email": "scottstots@gmail.com",
          "name": "Michael Scott"
        }
      },

      "allIds" : [7, 2, 9]
    },

    "events" : {
      "byId" : {
        "3" : {
          "id" : 3,
          "title" : "Watch Party",
          "description" : "come over and watch the NBA playoffs with us",
          "date" : "6/1/21",
          "start_time" : "6:00PM CT",
          "end_time" : "9:00PM CT",
          "category" : "Sports"
        },

        "12": {
          "id": 12,
          "title": "Frisbee Golf Tournament",
          "description": "frolf for charity and a chance for prizes",
          "date": "5/24/21",
          "start_time": "11:00AM CT",
          "end_time": "3:00PM CT",
          "category": "Charity"
        },
        "54": {
          "id": 54,
          "title": "Coffee Shop Board Games",
          "description": "set aside some time to chat over board games and coffee",
          "date": "6/05/21",
          "start_time": "9:00AM CT",
          "end_time": "11:00AM CT",
          "category": "Board Games"
        }
      },
      
      "allIds" : [3, 12, 54]
    },

    "registration" : {
      "byId" : {
        "1" : {
          "id" : 1,
          "attendee_id" : 4,
          "event_id" : 2
        },

        "17": {
          "id": 17,
          "attendee_id": 88,
          "event_id": 75
        },

        "56": {
          "id": 56,
          "attendee_id": 233,
          "event_id": 12
        }
      },

      "allIds" : [1, 17, 56]

    },

    "bookmarks" : {
      "byId": {
        "12" : {
          "id": 12,
          "bookmark_id" : 67,
          "event_id" : 87
        },

        "89": {
          "id": 89,
          "bookmark_id": 13,
          "event_id": 33
        },

        "82": {
          "id": 82,
          "bookmark_id": 97,
          "event_id": 4
        }
      },

      "allIds": [12, 89, 82]
    }
  },

  "categories" : {
    "biId" : {
      "7" : {
        "id" : 7,
        "genre" : "Sports",
        "description" : "Destination anything sports related"
      },

      "biId": {
        "35": {
          "id": 35,
          "genre": "Music",
          "description": "Discover you music tastes"
        },

        "biId": {
          "75": {
            "id": 75,
            "genre": "Charity",
            "description": "Come have fun for a good cause"
          }
        }
      },

    "allIds" : [7, 35, 75]
    }
  },

  "ui" : {
    "loading" : false,
    "modal" : "signup"
  },

  "session" : {
    "currentUserId": 33,
    "events_registered": 2
  },

  "errors" : {
    "login" : ["Incorrect username or password"],
    "signUp" : ["Invallid username or password"]
  }
}
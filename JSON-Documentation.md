**JSON Documentation**

We're going to need to keep track of multiple types of data, data and metadata. Data is the user inputted information like start time, event name, categorical tag, and event location. Metadata are all the data that we create based on the phone metric, e.g. posted time, posting location, number of views, etc. At the moment, these two types are combined together:

Example code from 3/23:

    {
      "place": "California Memorial Stadium", //User data
      "latitude": 37.871189, //Metadata
      "longitude": -122.250168, //Metadata
      "tag":["tech", "computer", "startup", "hackathon"], //User data
      "score": 100, //Metadata
      "user":"u_102031", //Metadata
      "comments":[
        {
          "user":"u_102011", //Metadata
          "body":"So excited!", //Comment user data
          "score": 34, //Metadata
          "latitude": 37.871189, //Metadata
          "longitude": -122.250168, //Metadata
          "time_posted":{ //All metadata
            "hour":0,
            "min":0,
            "second":0,
            "day":10,
            "month":8,
            "year":2014,
            "unix":1407398400
            }
        }
      ],
      
      "time_posted": // All metadata
      {
        "hour":0,
        "min":0,
        "second":0,
        "day":8,
        "month":8,
        "year":2014,
        "unix":1407398400
      },
      
      "module":
      {
        "type":"event", //metadata
        
        "data":{
          "title":"CalHacks", //user data
          "description": "UC Berkeley's largest collegiate hackathon. Open to all teams. Visit http://www.calhacks.io/ to register.", //user data
          "attendees": 10, //meta data
          "duration":129600, //user data
          "start_time": //user data
          {
            "hour":0,
            "min":0,
            "second":0,
            "day":3,
            "month":10,
            "year":2014,
            "unix":1412319600
          }
        }
      }
    }

The Basic Pin: This is the highest level data abstraction. All pins should have at least all these datas. 

Variable listing:
=================
place - Describes the location of the event based on the human way of reading location (ie landmark, building, address, etc)

latitude/longitude - Describes the location of the event based on the degree lat and long. These coordinates are determined by the event coordinator when they create the pin by placing it somewhere on the Google Maps.

tag - Used to quickly categorize the event. Hoping to use statistical and mathematical analysis to show events that the user will most likely enjoy

score - A way to keep track of how popular something is.

user - An anonymous ID that is used by the server to identify the original poster

comments - An array that contains a comment object

time_posted - A time object which indicates the time something was posted (whether it's a comment or a pin)

module - An abstract data type which has two properties, the "type" and "data"
    
- type - Describes what sort of module is used to contain the data. Depending on what type is, the data will be
           processed differently. 
    
- data - This is where the different types of pin come into play. How the data is organized in this module
           depends on the type of pin. Will go further into depth about each different type of module.

 
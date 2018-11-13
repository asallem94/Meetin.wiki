# sample state
```
{
  entities: {
     users:{
       1:{
          name: Sallem Ahmed,
          email: test1@gmail.com,
          image_url: sallem.png
          bio: "I am trying to get to know more people in the tech industry and build my knowledge through the network I create",
          hostingEventIds: [1],
          organizedGroupsIds: [1, 3],
          eventsAttending: [1, 3, 5],
          joinedGroups: [3, 2, 5]
         },
       2:{
          name: Simcha,
          email: test2@gmail.com,
          image_url: simcha.png
          bio: "Tech is a great industry to explore creativity and passion",
          hostingEventIds: [2],
          organizedGroupsIds: [2],
          eventsAttending: [1, 3, 4],
          joinedGroups: [3, 2, 5]
         },
       3:{
          name: Mashu,
          email: test3@gmail.com,
          image_url: machu.png,
          bio: "I love creating websites and have been specializing in frontend applications with javascript",
          hostingEventIds: [],
          organizedGroupsIds: [],
          eventsAttending: [1, 2, 4],
          joinedGroups: [3, 2, 5]
         }
     }
     groups:{
       1:{
          title: "App Academy Sept Cohort",
          img_url: "image/app_accademy.png",
          city: New York,
          latitude: 74.003459,
          longitude: 40.755293,
          description: ....,
          organizerId: 2
          memberCount: 4,
         }
     }
     events:{
       1:{
          title: "Study for Assessment 1",
          img_url: "image/sudying_hard.png",
          address: 22 W 38th St 10018 NY, New York,
          longitude: -73.984022,
          latitude: 40.751343,
          startDate: Dec 3, 2018 9:00 am
          endDate: Dec 3, 2018 6:00 pm
          description: "Lets start getting a head start on studying for recursion",
          host: 1,
          attendeesCount: 3,
          attendees: [1, 5, 6],
         }
     }
  }

  ui: {

    loading: true/false
  },

  errors: {

    login: ["Incorrect username/password combination"],
    commentForm: ["comment cannot be blank"],
  },

  session: { currentUserId: 25 }

}



BOUNUS:


     discussions:{
       1:{
          group_id: 1,
          questions: ....,
          comments: [1, 5, 6],
          interest_ids: [3, 4],
         }
       2:{
          group_id: 2,
          questions: ....,
          attendees: [2, 3, 4],
          interest_ids: [1, 2],
         }
     }
     interests:{
       1:{
          id: 1
          title: ...
          image_url:...
         }
       2:{
          id: 2
          title: ...
          image_url: ...
         }
       3:{
          id: 3
          title: ...
          image_url: ...
         }
       4:{
          id: 4
          title: ...
          image_url: ...
         }
     }
     comments:{
       1:{
          id: 1
          body: ...
          commentable_id:
          commentable_type: event
         }
       2:{
          id: 2
          body: ...
          commentable_id:
          commentable_type: event
         }
       3:{
          id: 3
          body: ...
          commentable_id:
          commentable_type: discussion
         }
       4:{
          id: 4
          body: ...
          commentable_id:
          commentable_type: discussion
         }
     }
```
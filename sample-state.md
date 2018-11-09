# sample state
```
{
  entities: {
     users:{
       1:{
          name: Sallem Ahmed,
          email: test1@gmail.com,
          bio: ...,
          hosting_event_ids: [1],
          hosting_event_ids: [1, 3]
         }
       2:{
          name: Simcha,
          email: test2@gmail.com,
          bio: ...,
          hosting_event_ids: [2],
          hosting_event_ids: [2]
         }
       3:{
          name: Machu,
          email: test3@gmail.com,
          bio: ...,
          hosting_event_ids: [],
          hosting_event_ids: []
         }
       4:{
          name: Oliver,
          email: test4@gmail.com,
          bio: ...,
          hosting_event_ids: [],
          hosting_event_ids: []
         }
       5:{
          name: Brian,
          email: test5@gmail.com,
          bio: ...,
          hosting_event_ids: [],
          hosting_event_ids: []
         }
       6:{
          name: Mateus,
          email: test6@gmail.com,
          bio: ...,
          hosting_event_ids: [],
          hosting_event_ids: []
         }
     }
     groups:{
       1:{
          title: "App Academy Sept Cohort",
          img_url: "image/app_accademy.png",
          city: New York,
          longitude: ....,
          latitude: ....,
          description: ....,
          member_ids: [1, 4, 5, 6],
          interest_ids: [1, 3, 4],
         }
     }
     events:{
       1:{
          title: "Study for Assessment 1",
          img_url: "image/sudying_hard.png",
          city: New York,
          longitude: ....,
          latitude: ....,
          description: ....,
          attendees: [1, 5, 6],
          interest_ids: [3, 4],
         }
     }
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
```
```
{
   Entities: {
      quests: {
          1: {
             id: 1,
             name: "Find the treasure",
             category_id: 1,
             details: "Search a location and find the treasure!",
             creator_id: 1
           }
         },
      reviews: {
         1: {
            id: 1,
            adventurer_id: 2,
            reviewer_id: 11,
            body: "Xarxis was amazing! She defeated the golemns and returned the item no time!!"
           }
        },
      categories: {
         1: {
            id: 1,
            category_name: "Fetch",
            example_description: "Locate a buried treasure"
           }
        },
      users: {
        11: {
           id: 11,
           user_name: Beatrice Lartha,
           adventurer: false
           }
        2: {
           id:2,
           user_name: Xarxis Larm,
           adventurer: true,
           pitch: "I get the job done faster than anyone!"
           category_id: [1,4]
           reviews_id: [1,2,3]
           }
        }
   },
   ui: {
     loading: true/false,
     helpModal: {clicked: true/false}
   },
   Errors: {
     login: ["Incorrect Username password combination"],
     reviewForm: ["Review Form body can't be blank"],
     pitchForm: ["Pitch can't be blank"],
     questForm: ["Quest name can't be blank", "Quest details can't be blank"]
   },
   Session: { CurrentUserId: 11 }
}
```
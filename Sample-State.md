```javascript
{
  entities: {
    users: {
      7: {
        id: 7,
        fname: "Jenny",
        lname: "Zang",
        email: "jzang@ok.com",
        birthday: 07/04/1999,
        gender: "Female",
        bio: "Enjoy every moment!",
        relationship_status: "Married",
        authoredPosts: [2],
        authoredComments: [1, 3],    
        friends: [8]
      },
      8: {
        id: 8,
        fname: "Tiffany",
        lname: "Chin",
        email: "tchin@ok.com",
        birthday: 03/28/1994,
        gender: "Female",
        bio: "good vibes only",
        currentCity: "New York City, NY",
        relationship_status: "Married",
        authoredPosts: [1, 3],
        authoredComments: [1],    
        friends: [7, 25],
        receivedFriendRequest: [18]   
      },
      18: {
        id: 18,
        fname: "Rey",
        lname: "Kilo",
        email: "rkilo@ok.com",
        birthday: 01/02/1993,
        gender: "Male",
        currentCity: "Bronx, NY",
        authoredPosts: [4],
        sentFriendRequest: [8]   
      },
      25: {
        id: 25,
        fname: "Vincent",
        lname: "Coolguy",
        email: "vcoolguy@ok.com",
        birthday: 11/15/1988,
        gender: "Male",
        friends: [8]   
      },
    },
    posts: {
      1: {
        id: 1,
        authorId: 8,
        userId: 8,
        body: "Ugh I just had the best Thai food EVER.",
        createdAt: "May 18 at 12:50 PM",
        likerIds: [7]   
      },
      2: {
        id: 2,
        authorId: 7,
        userId: 8,
        body: "Your cat is so cute!",
        createdAt: "May 23 at 2:18 PM",
        likerIds: [8, 25]  
      },
      3: {
        id: 3,
        authorId: 8,
        userId: 7,
        body: "Let's hang out soon!",
        createdAt: "10 hrs"
      },
      4: {
        id: 4,
        authorId: 18,
        userId: 18,
        body: "Lookbook is awesome!",
        createdAt: "Just now",
        likerIds: [18]   
      },
    },
    comments: {
      1: {
        id: 1,
        userId: 7,
        postId: 1,
        body: "Where did you go?",
        createdAt: "1w"   
      },
      2: {
        id: 2,
        userId: 8,
        postId: 1,
        parentCommentId: 1
        body: "I went to Thai Villa!",
        createdAt: "3d" 
        likerIds: [7]   
      },
      3: {
        id: 3,
        userId: 7,
        postId: 1,
        parentCommentId: 2
        body: "Mmm that place looks gooood. I need me some Pad Thai right about now.",
        createdAt: "2h" 
        likerIds: [8]  
      },
    },
  },
  ui: {
    loading: true/false,
    modal: 'Create Post',
    mode: 'dark'/'light',
  },
  errors: {
    login: ["Incorrect username/password combination"],
    postForm: ["Post cannot be blank"],
    commentForm: ["Comment cannot be blank"],
  },
  session: { currentUserId: 18 }
}
```
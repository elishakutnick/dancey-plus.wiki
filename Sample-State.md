```javascript

 entities: {
    users: {
      1: {
        id: 1,
        name: "Sam Smith",
        email: "sam123@gmail.com",
      },
      2: {
        id: 2,
        name: "John Legend",
        email: "johnthelegend@yahoo.com",
      },
      3: {
        id: 3,
        name: "Queen Bey",
        email: "beyonceisqueen@hotmail.com",
      }
    },
    videos: {
      1: {
        id: 1,
        title: "Stomp the Yard",
        tag_ids: [2, 5],
      },
      2: {
        id: 2,
        title: "GRV 2nd Place | FRONTROW | World of Dance #WODLA '14",
        tag_ids: [3, 5],
      },
      3: {
        id: 3,
        title: "Intermediate Advanced Ballet Barre | Kathryn Morgan",
        tag_ids: [1, 4],
      },
    tags: {
      1: {
        id: 1,
        tag: "Movie",
        video_ids: [2,5],
      },
      2: {
        id: 2,
        tag: "Tutorial",
        video_ids: [1],
      },
      3: {
        id: 3,
        tag: "Performance",
        video_ids: [3,4],
      },
      4: {
        id: 4,
        tag: "Ballet",
        video_ids: [7,9],
      },
      5: {
        id: 5,
        tag: "Hip-Hop",
        video_ids: [1,2,4],
      },
    }
  },
  video_tags: {
   1: {
   },
   2: {
   },
  },

  user_saved_video: {
   1: {
   },
   2: {
   },
  },
  
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Invalid username/password credentials"],
    password: ["Password must be at least 7 characters long"],
  },
  session: { 
    currentUserId: 1 
  }
}
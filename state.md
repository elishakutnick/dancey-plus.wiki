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
        tag_ids: [2, 8],
      },
      2: {
        id: 2,
        title: "GRV 2nd Place | FRONTROW | World of Dance #WODLA '14",
        genre_ids: [3, 8],
      },
      3: {
        id: 3,
        title: "Intermediate Advanced Ballet Barre | Kathryn Morgan",
        genre_ids: [1, 7],
      },
    tags: {
      1: {
        id: 1,
        tag: "Movie",
        video_ids: [2],
      },
      2: {
        id: 2,
        tag: "Tutorial",
        video_ids: [1],
      },
      3: {
        id: 3,
        tag: "Performance",
        video_ids: [],
      },
      4: {
        id: 4,
        tag: "Concept Video",
        video_ids: [3],
      },
      5: {
        id: 5,
        tag: "Class Footage",
        video_ids: [1,3],
      },
      6: {
        id: 6,
        tag: "Miscellaneous",
        video_ids: [1,3],
      },
      7: {
        id: 7,
        tag: "Ballet",
        video_ids: [1,3],
      },
      8: {
        id: 8,
        tag: "Hip-Hop",
        video_ids: [1,3],
      },
      9: {
        id: 9,
        tag: "Jazz",
        video_ids: [1,3],
      }, 
      10: {
        id: 10,
        tag: "Lyrical",
        video_ids: [1,3],
      }, 
      11: {
        id: 11,
        tag: "Contemporary",
        video_ids: [1,3],
      }, 
    }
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
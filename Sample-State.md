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
      },
    },
    videos: {
      1: {
        id: 1,
        title: "Stomp the Yard"
      },
      2: {
        id: 2,
        title: "GRV 2nd Place | FRONTROW | World of Dance #WODLA '14"
      },
      3: {
        id: 3,
        title: "Intermediate Advanced Ballet Barre | Kathryn Morgan"
      },
    },
    tags: {
      1: {
        id: 1,
        name: "Movie"
      },
      2: {
        id: 2,
        name: "Tutorial"
      },
      3: {
        id: 3,
        name: "Performance"
      },
      4: {
        id: 4,
        name: "Ballet"
      },
      5: {
        id: 5,
        tag: "Hip-Hop"
      },
    },
    video_tags: {
      1: {
        id: 1,
        tagId: 4,
        videoId:6
      },
      2: {
        id: 2,
        tagId: 10,
        videoId: 2
      },
    },
    user_saved_video: {
      1: {
        id: 1,
        userId: 10,
        videoId: 2,
        createdAt: 10/10/2019
      },
      2: {
        id: 2,
        userId: 4,
        videoId: 3,
        createdAt: 01/02/2020
      },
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
```{
  current_user: {
    id: 1,
    name: 'Elisha',
    email: 'elisha@gmail.com',
  }
  home: {
    tags: { 
      1: { 
        id: 1, 
        name: 'hip hop',
        videos: [
          {id: 1, title: 'Stomp the Yard'}, 
          {id: 2, title: 'Movie'}, 
          {id: 3, title: 'Tutorial'}
        ], 
      }
    }
  },
  search: {
    videos: {
      1: {
        id: 1, title: 'Stomp the Yard'
      }
    }
  }
  watchlist: {
    videos: {
      1: {
        id: 1, title: 'Stomp the Yard'
      }
    }
  }
  tag: {
    tags: { 
      1: { 
        id: 1, 
        name: 'hip hop', 
        videos: [
          {id: 1, title: 'Stomp the Yard'}, 
          {id: 2, title: 'Bring it On'}, 
          {id: 3, title: 'Tutorial'}
        ], 
      }
      2: { 
        id: 1, 
        name: 'movies', 
        videos: [
          {id: 1, title: 'Stomp the Yard'}, 
          {id: 2, title: 'Bring it On'}, 
          {id: 3, title: 'Tutorial'}
        ], 
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Invalid username/password credentials"],
    password: ["Password must be at least 7 characters long"],
  },
}```
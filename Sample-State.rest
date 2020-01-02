{
  entities: {
    projects: {
      1: {
        id: 101,
        title: "The world's first KS project"
        creatorId: 1,
        category: "Technology"
        createdAt: "2020-01-01 12:00:00"
        updateAt: "2020-01-01 12:00:00"
        dueDate: "2020-2-17 12:00:00"
        body: "Campaign body / project description",
        thumbnail: "s3.amazonaws.com/images/01.jpg"
        videoLink: "s3.amazonaws.com/videos/01.mp4"
        city: "San Francisco"
        country: "United States"
        pledgeIds: [1,2,3]
        pledgeAmount: 10000
        funded: 20000
      },
      2: {
        id: 2,
        body: "The world's second KS project"
        creatorId: 2,
        category: "Music"
        dueDate: "2020-2-18 12:00:00"
        thumbnail: "s3.amazonaws.com/images/02.jpg"
        city: "San Francisco"
        country: "United States"
        pledgeAmount: 20000
        funded: 5000
      }
    },
    users: {
      1: {
        id: 1,
        name: "creator01",
        avatar: "s3.amazonaws.com/avatar/default.jpg"      
      },
      2: {
        id: 2,
        name: "creator02",
        avatar: "s3.amazonaws.com/avatar/default.jpg"
      },
      3: {
        id: 3,
        name: "backer01",
        avatar: "s3.amazonaws.com/avatar/default.jpg"
        backedProjects: [1, 2],
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
  },
  session: { currentUserId: 3 }
}
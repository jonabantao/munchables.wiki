# Sample State

        {
          entities: {
            users: {
              12: {
                id: 12,
                username: "most_majestic_corgi",
                profile_img_url: "https://i.imgur.com/sPhLIKY.jpg",
                authored_comments: [2],
                authored_recipes: []
              },
              23: {
                id: 23,
                username: "robin_red",
                profile_img_url: "https://cdn.vectorstock.com/i/thumb-large/27/38/cartoon-man-profile-vector-14982738.jpg",
                authored_comments: [1],
                authored_recipes: []
              },
              31: {
                id: 31,
                username: "chef_romsoy",
                profile_img_url: "http://i2.kym-cdn.com/photos/images/newsfeed/000/041/153/An_Excellent_JPEG2.jpg",
                authored_comments: [],
                authored_recipes: [1]
              }
            },
            recipes: {
              1: {
                id: 1,
                title: "A most excellent recipe",
                body: "A most excellent body",
                video_id: 1,
                picture_id: [1, 2],
                author_id: 31
              },
            },
            videos: {
              1: {
                id: 1,
                title: "A most excellent video",
                img_url: "http://www.youtube.com/..."
              }
            },
            recipe_imgs: {
              1: {
                id: 1,
                img_url: "http://i.imgur.com/MevJ2Bx.jpg"
              }
            },
            comments: {
              1: {
                id: 1,
                comment: "What a story Mark!"
                author_id: 23,
                recipe_id: 1
              },
              2: {
                id: 2,
                comment: "Durian is gross",
                author_id: 12
                recipe_id: 1
              }
            },
          },
          ui: {
            loading: true / false
          },
          errors: {
            login: ["Incorrect username or password"],
            recipeForm: ["Title cannot be blank"]
          },
          session: {
            id: 72,
            username: "baa_sheep",
            profile_img_url: "http://i.imgur.com/FOJUy9Z.jpg"
          }
        }
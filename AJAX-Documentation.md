## Pulling all posts to my "stream"

  `/` to get a json response of all posts that are visible to logged in user in order to display on homepage.
 
  ```
function fetchPosts(){
            $.ajax({
                type: 'GET',
                url: "{% url 'posts:all_posts_api' %}",
                dataType: 'json',
                success: (data, status) => {
                    // Get the latest post from the API
                    var postLatestFromApi = data[0];
                    // Get the latest post from the DOM
                    var rootFirstChild = document.getElementById("my_node").firstChild;
                    var postLatestElement = rootFirstChild ? rootFirstChild.nextElementSibling : null;
                    var postLatestElementId = postLatestElement ? postLatestElement.id : "empty";
                    if (postLatestElementId == "empty") {
                        var postCardsHtml = '';
                        data.map(post => {
                            postCardsHtml += createPostCard(post);
                        });
                        document.getElementById("my_node").innerHTML += postCardsHtml;
                    }
                    else if (postLatestElementId != postLatestFromApi.id) {
                        console.log(postLatestElement)
                        var rootElement = document.getElementById("my_node")
                        rootElement.innerHTML = createPostCard(postLatestFromApi) + rootElement.innerHTML
                    }

                    // Inject bootstrap class card-img-bottom to constrain inline image sizes
                    document.querySelectorAll("#post-content img:not(.card-img-bottom)").forEach(postContentInlineImg =>
                        postContentInlineImg.classList.add('card-img-bottom')
                    );
                },
                error: (error) => {
                    console.log(error);
                }
            });
            setTimeout(fetchPosts, 5000);
        }
```

- Method: GET

## Pulling all of my posts to my timeline

  `authors/{AUTHOR_ID}/posts/` to get a json response of all of the current logged in user posts.

  ```
function fetchPosts() {
            $.ajax({
                type: 'GET',
                url: "{% url 'posts:my_posts_api' author_id %}",
                dataType: 'json',
                success: (data, status) => {
                    var postsList = data.posts;
                    // Get the latest post from the API
                    var postLatestFromApi = postsList[0];
                    // Get the latest post from the DOM
                    var rootFirstChild = document.getElementById("root").firstChild;
                    var postLatestElement = rootFirstChild ? rootFirstChild.nextElementSibling : null;
                    var postLatestElementId = postLatestElement ? postLatestElement.id : "empty";
                    if (postLatestElementId == "empty") {
                        var postCardsHtml = '';
                        postsList.map(post => {
                            postCardsHtml += createPostCard(post);
                        });
                        document.getElementById("root").innerHTML += postCardsHtml;
                    }
                    else if (postLatestElementId != postLatestFromApi.id) {
                        console.log(postLatestElement)
                        var rootElement = document.getElementById("root")
                        rootElement.innerHTML = createPostCard(postLatestFromApi) + rootElement.innerHTML
                    }

                    // Inject bootstrap class card-img-bottom to constrain inline image sizes
                    document.querySelectorAll("#post-content img:not(.card-img-bottom)").forEach(postContentInlineImg =>
                        postContentInlineImg.classList.add('card-img-bottom')
                    );
                },
                error: (error) => {
                    console.log(error);
                }
            });
            setTimeout(fetchPosts, 5000);
        }
  ```
- Method: GET




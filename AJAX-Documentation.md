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

## Adding a new comment to post that is visible to me
`authors/<author_id>/posts/<post_id>/comments` to add a new comment to a visible post, live update on both backend and frontend
```
$(document).ready(function ClickOnComment(){
            $(".save-comment").off('click').on('click', function(){
                var _postid=$(this).data('answer')
                var _comment=$(".comment-text-postID".replace("postID", _postid)).val();
                
                // AJX
                $.ajax({
                    url:"/authors/{{user.author.id}}/posts/postid/comments".replace("postid", _postid),
                    type: "post",
                    data:{
                        comment:_comment,
                        post:_postid,
                        csrfmiddlewaretoken:"{{csrf_token}}"
                    },
                    dataType: 'json',
                    
                    success:function(res){
                        if(res.bool==true){
                            $(".comment-text-postID".replace("postID", _postid)).val('')

                            // Added new comment
                            var _url = "{% url 'author_manager:profile' user.author.id%}";
                            var _html=' <div class=" justify-content-center py-2">\
                                                <div class="pb-2 px-2 mx-2" \
                                                style="background-color: #00000008; box-shadow: 5px 5px 2px #cccccc;" \
                                                >  <span class="card-text"> '+_comment+'</span> \
                                                    <div class="d-flex justify-content-between py-1 pt-2" style="font-size: 13px";> \
                                                        <span ><a href='+_url+'> \
                                                        {{request.user.author}}</a></span> \
                                                        <span>'+Timestamp(res.published)+'</span> \
                                                    </div> \
                                                </div> \
                                        </div> \
                                        ';
                            
                            $(".comment-wrapper-postID".replace("postID", _postid)).prepend(_html);
                        }
                        $(".save-comment").removeClass('disabled');
                    }
                })
            }) 
        })
```
- Method: POST

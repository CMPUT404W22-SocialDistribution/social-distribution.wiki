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

## Pulling remote followers, followings and friends.

  `authors/{AUTHOR_ID}/friends` to get the json response of all the remote followers, followings and friends of the logged-in user for displaying on the friends view

```
function fetchRemoteFriends(){
        $.ajax({
            type: 'GET',
            url: "{% url 'author_manager:remotefriends_api' user.author.id %}",
            dataType: 'json',
            success: (data, status) => {
                const no_following = `<h5 class="form-text" style="font-size: 16px">Haven't had any followings yet !</h5>`
                const no_follower = `<h5 class="form-text" style="font-size: 16px">Haven't had any followers yet !</h5>`
                const no_friend = `<h5 class="form-text" style="font-size: 16px">Haven't had any friends yet !</h5>`
                
                //remote followings:
                followingsHtml = document.getElementById("remote_followings");
                document.getElementById("remote_fetching").remove();
                if (document.getElementById("local_following") == null && data.followings.length == 0){
                    followingsHtml.innerHTML += no_following
                }
                else {
                    let remoteFollowingCardsHtml = '';
                    data.followings.map(following => {
                        if (following.profileImage == 'null'){
                            following.profileImage = '/static/img/profile_picture.png'
                        }
                        remoteFollowingCardsHtml += createFollowingCard(following);
                    });
                    followingsHtml.innerHTML += remoteFollowingCardsHtml;
                }

                //remote followers:
                followersHtml = document.getElementById("remote_followers");
                document.getElementById("remote_fetching").remove();
                if (document.getElementById("local_follower") == null && data.followers.length == 0){
                    followersHtml.innerHTML += no_follower
                }
                else{
                    let remoteFollowerCardsHtml = '';
                    data.followers.map(follower => {
                        if (follower.profileImage == 'null'){
                            follower.profileImage = '/static/img/profile_picture.png'
                        }
                        remoteFollowerCardsHtml += createFollowerFriendCard(follower);
                    });
                    followersHtml.innerHTML += remoteFollowerCardsHtml;
                }

                //remote friends:
                friendsHtml = document.getElementById("remote_friends");
                document.getElementById("remote_fetching").remove();
                if (document.getElementById("local_friend") == null && data.friends.length == 0){
                    friendsHtml.innerHTML += no_friend
                }
                else{
                    let remoteFriendCardsHtml = '';
                    data.friends.map(friend => {
                        if (friend.profileImage == 'null'){
                            friend.profileImage = '/static/img/profile_picture.png'
                        }
                        remoteFriendCardsHtml += createFollowerFriendCard(friend);
                    });
                    friendsHtml.innerHTML += remoteFriendCardsHtml;   
                }
            },
            error: (error) => {
                console.log(error);
            }
        });
    }
```
- Method: GET

  `/` to get the numbers of remote followers, followings and friends of the logged-in user, then display the total number (both local and remote) of followers, followings and friends on homepage

```
function fetchRemoteFriends(){
        $.ajax({
            type: 'GET',
            url: "{% url 'author_manager:remotefriends_api' user.author.id %}",
            dataType: 'json',
            success: (data, status) => {
                num_rfollowings += data.followings.length;
                num_rfollowers +=  data.followers.length;
                num_rfriends += data.friends.length;
            },
            error: (error) => {
                console.log(error);
            }
        });
    }
```
- Method: GET

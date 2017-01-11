# Changes in the functions.php file:
***

All changes described on this page are either in the `functions.php` of the **Parent theme** or the **Child Theme**. Each change is described shortly and also where it's made in which of the 2 themes.

***

_**Child Theme**_:
Description:
_This change allows the administrator or the "Koordinator" role inside the Wordpress Backend, to change the author of a post. Normally in the dropdown of the post, only the administrators are listed. This filter adds all users on the wordpress site in the dropdown menu_

Code:
> // Filter to fix the Post Author Dropdown
> add_filter('wp_dropdown_users', 'theme_post_author_override');
> function theme_post_author_override($output)
> {
>     global $post, $user_ID;
>      
>   // return if this isn't the theme author override dropdown
>   if (!preg_match('/post_author_override/', $output)) return $output;
>  
>   // return if we've already replaced the list (end recursion)
>   if (preg_match ('/post_author_override_replaced/', $output)) return $output;
>  
>   // replacement call to wp_dropdown_users
>     $output = wp_dropdown_users(array(
>       'echo' => 0,
>         'name' => 'post_author_override_replaced',
>         'selected' => empty($post->ID) ? $user_ID : $post->post_author,
>         'include_selected' => true
>     ));
>  
>     // put the original name back
>     $output = preg_replace('/post_author_override_replaced/', 'post_author_override', $output);
>  
>   return $output;
> }
# do_action($syncName/complete);
This hook is run once all chunks of a job are processed. It is very useful to add cleanup functionality. The sync data can still be accessed at this time, meaning you can also work with that data.

## Example:
If a class child of "Sync" contains a function called "after_sync_complete" it will automatically be executed and the library will hook it up for you.

```php
class My_Posts extends CSV_Sync
{
    use SFTP_Sync;

    // [...] Other functions are required here

    public function after_sync_complete(): void
    {
        $post_ids = $this->get_sync_data('post_ids') ?: [];

        // Delete all posts that are not in the sync data
        $posts = get_posts([
            'post_type'      => 'posts',
            'posts_per_page' => -1,
            'fields'         => 'ids',
            'post_status'    => array('pending', 'draft', 'future', 'publish'),
            'post__not_in'   => $post_ids,
        ]);

        foreach ($posts as $post) {
            wp_delete_post($post, false);
        }
    }
}
```

This also works for sequential syncs. Using `add_action()` you can of course use this action hook to add your very own callbacks.


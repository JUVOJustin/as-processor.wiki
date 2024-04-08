# do_action($syncName_complete);
This hook is run once all chunks of a job are processed. It is very useful to add cleanup functionality. The sync data can still be accessed at this time, meaning you can also work with that data.

```php
class My_Posts extends CSV_Sync
{
    use SFTP_Sync;

    public function __construct()
    {
        parent::__construct();
        add_action($this->get_sync_name() . '_complete', [$this, 'after_sync_complete']);
    }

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

This also works for sequential syncs.


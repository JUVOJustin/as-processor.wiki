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

# do_action($syncName/fail);
This hook is run when a sync job fails due to an exception. It provides a way to handle errors and perform any necessary actions in case of a failure.

## Example:
If a class child of "Sync" contains a method called "on_fail", it will automatically be executed when a sync job fails. The library will hook it up for you.

```php
class My_Posts extends CSV_Sync
{
    use SFTP_Sync;
    // [...] Other functions are required here
    public function on_fail(\ActionScheduler_Action $action, Exception $e): void {
        // Log the error
        error_log("Sync failed: " . $e->getMessage());

        // You might want to store the error in a custom table or option
        update_option('my_last_sync_error', [
            'timestamp' => current_time('mysql'),
            'message' => $e->getMessage(),
            'action_id' => $action->get_id()
        ]);

        // If you have a notification system, you could trigger it here
        do_action('my_sync_failed_notification', $e->getMessage(), $action->get_id());

        // You might want to attempt some recovery or cleanup
        $this->cleanup_failed_sync();
    }

    private function cleanup_failed_sync(): void {
        // Implement any necessary cleanup logic here
        // For example, you might want to revert any partial changes
        // or release any locks that were set during the sync process
    }
}
```

In this example, the `on_fail` method is called automatically when a sync job fails. It receives two parameters:
1. `$action`: An instance of `\ActionScheduler_Action`, which represents the failed action.
2. `$e`: The `Exception` that caused the failure.

The method demonstrates several generic error handling techniques:
1. Logging the error message
2. Storing error details in the WordPress options table
3. Triggering a custom action for notifications (which can be hooked into by other parts of the system)
4. Calling a cleanup method to handle any necessary recovery steps

This approach provides a flexible framework for error handling that can be customized as needed for different sync implementations.
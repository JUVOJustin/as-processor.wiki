## **Custom Hooks**

### `{$sync_name}/process_chunk`

- **Description**: Runs when a chunk is scheduled for processing.
- **Parameters**:
    - `int $chunk_id`: The database ID of the chunk to process.
- **Usage Example**:
  ```php
  add_action('my_sync/process_chunk', function ($chunk_id) {
      // Process the chunk data
  });
  ```

---

### `{$sync_name}/complete`

- **Description**: Triggered when all the actions within a synchronization group are completed successfully. If a class
  child of "Sync" contains a function called `after_sync_complete` it will automatically be executed and the library
  will hook it up for you.
- **Parameters**:
    - `string $group_name`: The group name of the sync
- **Usage Example**:
  ```php
  add_action('my_sync/complete', function ($group_name) {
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
  });
  ```

---

### `{$sync_name}/fail`

- **Description**: Triggered when a synchronization task within the group fails. If a class child of "Sync" contains a
  method called `on_fail`, it will automatically be executed when a sync job fails. The library will hook it up for you.
- **Parameters**:
    - `ActionScheduler_Action $action`: The failed action object.
    - `Exception $exception`: The exception that caused the failure.
    - `int $action_id`: The ID of the failed action.
- **Usage Example**:
  ```php
  add_action('my_sync/fail', function ($action, $exception, $action_id) {
      // Log the error
      error_log("Sync failed: " . $exception->getMessage());

      // You might want to store the error in a custom table or option
        update_option('my_last_sync_error', [
            'timestamp' => current_time('mysql'),
            'message' => $exception->getMessage(),
            'action_id' => $action_id
        ]);

        // If you have a notification system, you could trigger it here
        do_action('my_sync_failed_notification', $exception->getMessage(), $action_id);
  }, 10, 3);
  ```

---

### `{$sync_name}/timeout`

- **Description**: Runs when a scheduled action for the sync times out.
- **Parameters**:
    - `ActionScheduler_Action $action`: The action object that timed out.
    - `int $action_id`: The ID of the action that timed out.
- **Usage Example**:
  ```php
  add_action('my_sync/timeout', function ($action, $action_id) {
      // Handle timeout logic, like re-queuing the action
  }, 10, 2);
  ```

---

### `{$sync_name}/cancel`

- **Description**: Triggered when an action is explicitly canceled.
- **Parameters**:
    - `ActionScheduler_Action $action`: The canceled action object.
    - `int $action_id`: The ID of the action that was canceled.
- **Usage Example**:
  ```php
  add_action('my_sync/cancel', function ($action, $action_id) {
      // Handle cancellation
  }, 10, 2);
  ```

---

### `asp/chunks/cleanup`

- **Description**: A scheduled daily cron job that removes old chunk data based on configured conditions.
- **Parameters**: None.
- **Usage Example**:
  ```php
  add_action('asp/chunks/cleanup', function () {
      // Log or customize cleanup behavior
  });
  ```

---

## **Custom Filters**

### `asp/sync_data/lock_ttl`

- **Description**: Filters the time-to-live (TTL) duration for a transient lock used by the synchronization process.
- **Parameters**:
    - `int $ttl`: The default time-to-live for locks (default: 5 minutes).
    - `string $key`: The key of the lock being set.
- **Usage Example**:
  ```php
  add_filter('asp/sync_data/lock_ttl', function ($ttl, $key) {
      return $ttl * 2; // Double the lock TTL
  }, 10, 2);
  ```

---

### `asp/chunks/cleanup/interval`

- **Description**: Filters the retention period for chunks before cleanup is triggered.
- **Parameters**:
    - `int $interval`: The interval in seconds (default: 14 days).
- **Usage Example**:
  ```php
  add_filter('asp/chunks/cleanup/interval', function ($interval) {
      return 30 * DAY_IN_SECONDS; // Extend the retention period to 30 days
  });
  ```

---

### `asp/chunks/cleanup/status`

- **Description**: Filters the status of chunks eligible for cleanup. For example, alter this filter to only clean up
  chunks with a specific processing status.
- **Parameters**:
    - `ProcessStatus|string $status`: The chunk status to clean up (default: `ProcessStatus::ALL`).
- **Usage Example**:
  ```php
  add_filter('asp/chunks/cleanup/status', function ($status) {
      return ProcessStatus::FINISHED; // Only clean up finished chunks
  });
  ```

---

### `asp/sync_data/max_wait_time`

- **Description**: Filters the maximum amount of time (in seconds) the process should wait to acquire a lock before failing. This filter allows adjustment of the wait time to prevent premature failure or long waits, depending on system performance and concurrency requirements.
- **Parameters**:
    - `float $max_wait_time`: Default maximum time (in seconds) allowed for waiting (default: `5` seconds).
    - `string $key`: The unique key for the synchronization data being locked.
    - `float $total_wait_time`: The current total time (in seconds) spent waiting for the lock.

- **Usage Example**:
  ```php
  add_filter('asp/sync_data/max_wait_time', function ($max_wait_time, $key, $total_wait_time) {
      // Increase the wait time to 10 seconds for a specific key
      if ($key === 'custom_key') {
          return 10;
      }

      // Default back to the provided max wait time
      return $max_wait_time;
  }, 10, 3);
  ```
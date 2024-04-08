The library allows you to group individual syncs into a sequence. The main benefit is, that the jobs are executed in exactly the order you defined. Also, sync data can be shared between jobs.

A real world example would be a sync with multiple CSV files updating the same post type. If you want to delete the posts, that were not synced, you need to store the Post IDs through the lifetime of multiple jobs.

To create a simple sequence, you need to extend `juvo\AS_Processor\Sequential_Sync`. Here is a full example:

```php
class Products extends Sequential_Sync
{

    public function get_sync_name(): string
    {
        return "My/Products";
    }

    /**
     * @throws \Exception
     */
    public function callback(): void
    {
        $this->enqueue(new Product_1());
        $this->enqueue(new Product_2());

        $this->start();
    }

    public function schedule(): void
    {

        if (as_has_scheduled_action($this->get_sync_name())) {
            return;
        }

        as_schedule_cron_action(
            time(),
            '0 02 * * 0', $this->get_sync_name()
        );
    }
}
```

This Code creates a sequence and adds two sync jobs to it. To make the cron working, register it somewhere in your code:
```php
add_action('init', [new Products(), 'schedule'])
```

Alternatively, you can also run the `callback` function or the following hook anywhere else in your code to get the sequence stated: `do_action("My/Products");`

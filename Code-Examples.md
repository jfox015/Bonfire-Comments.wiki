## Create comment thread and attach to content at time of insert

Comment threads are spawned and attached to their related content at the time the content is created (inserted) into the database. Here is an example of calling the using the Comments Model to generate a new comments thread id when creating a new news article using the [Bonfire::News Module](https://github.com/jfox015/Bonfire-News).

**News Content Controller**

    if ($type == 'insert')
    {
        $thread_id = 0;
        if (in_array('comments',module_list(true))) 
        {
            if(!isset($this->comments_model)) 
            {
                $this->load->model('comments/comments_model');
            }
            $thread_id = $this->comments_model->new_comments_thread('news');
        }
        $data = $data + array('comments_thread_id'=>$thread_id,'created_by'=>$this->current_user->id);
        return $this->news_model->insert($data);
    }

## Display comments attached to content

To display comments for a **news article**:

**Controller**

    // Load comment thread id attached to content 
    $comments_thread_id = $article->comments_thread_id;
    // Test if comment module exists and if so, load parsed content
    $comments = (in_array('comments',module_list(true))) ?     modules::run('comments/thread_view_with_form',$comments_thread_id) : '';
    // Set content to template
    Template::set('comment_form', $comments);

    // Count comments
    $comment_count = (in_array('comments',module_list(true))) ? modules::run('comments/count_comments',$comments_thread_id) : 0;
    Template::set('comment_count', $comment_count);

**View**

    // COMMENTS
    <?php
    if (isset($comment_form) && !empty($comment_form)) : ?>
            <!-- COMMENTS -->
        <h3><?php echo lang('nw_article_comments'); ?></h3>
        <?php 
        echo ($comment_form);
    elseif (isset($comment_count) && !empty($comment_count)) :
        echo ('<h4><span class="label">'.$comment_count.'</span> Comments</h4>');
    endif;
    ?>
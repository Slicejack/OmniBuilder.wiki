Creating post types with OmniBuilder is easy. All you need to do is to use and instantiate OmniBuilder\Custom_Post_Type class.

	<?php

	use OmniBuilder\Custom_Post_Type;

	$project = new Custom_Post_Type( 'project' );

You can also pass additional argumets supported by the WordPress API as a third parameter (second parameter will be used for meta boxes).

	use OmniBuilder\Custom_Post_Type;

	$project = new Custom_Post_Type( 'project', array(), array(
		'supports' => array( 'title', thumbnail' )
	) );

Feel free to create as many custom post types as you wish!

	use OmniBuilder\Custom_Post_Type;

	$project = new Custom_Post_Type( 'project' );
	$location = new Custom_Post_Type( 'location' );

### Further reading

* [Creating custom meta boxes with OmniBuilder](https://github.com/Slicejack/OmniBuilder/wiki/Custom-Meta-Boxes)
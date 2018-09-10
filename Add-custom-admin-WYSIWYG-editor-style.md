Add an external (google font && internal custom styleseet).

<?php
// Register Editor Stylesheet
function custom_add_editor_styles() {
    // Easily add a Google Font to the Editor
    $font_url = str_replace( ',', '%2C', '//fonts.googleapis.com/css?family=Indie+Flower' );
    add_editor_style( $font_url );
    add_editor_style('custom-editor-styles.css');
}

add_action('admin_init', 'custom_add_editor_styles');
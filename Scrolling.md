This page discusses the [v] link which scrolls you to the next comment which is not marked red. I may in the future change this to go to the next entirely unmarked comment.

This feature works by looking up the comment id of the table row in the table of comments (class comment-tree). It is then used as the location.hash, which scrolls automatically to the div which has that id.

This is feedback from an ATG test session on Fri. April 8, 2016.

A. **Course Collections**
  1. User expects to be able to get to the library from the course collections list, but they can only get to it when they are editing a specific collection.

B. **Edit Collection**
  1. Show the user some visual indication when they've added an image from the course library to their collection (checkmark next to image?). This is a big issue when they are in list view and there are a lot of images, because they may have scrolled down so much they can no longer see the collection panel on the screen.
  1. Not obvious how to edit the collection title (need to know to look for the pencil icon and click on it.) ([See recommandation](https://github.com/Harvard-ATG/ATG-UX/commit/54172e9c93b25418da869146df8e7f632087edca#diff-542ccaffd3c6cc96030425fbb552f75a))
  1. User expects to be able to change the layout of the collection from gallery/thumbnails to some kind of list view in the same way they can when viewing the course image library.
  1. User expects to be able to upload a TIFF file, which is the only viable option to JP2 for very high-res images since JP2 requires a license.
  1. User expects to be able to search library by file name/title to find an image they want to add to their collection.
  1. Ability to set a description for the collection (expect it to be near the title field?).
  1. Ability to reorder images in the collection. This appears to be a regression since that ability is no longer present in the tool.
  1. When the list of collections gets too long (i.e. 12+), the last collection's gear icon menu gets cut off.
  1. Have we considered adding the ability to publish/unpublish collections?
  1. On the *View Image* icon in the course image library, should specify that it's *View/Edit*, otherwise it might not be clear to the user that that's where they go to edit the image information.

C. **Image Detail**
  1. Section heights are a little offset.
  1. Images slow to load when very high-res (i.e. 16mb+). 
  1. [FIXED](https://github.com/Harvard-ATG/media_management_lti/pull/53/commits/8156115a2c41a4ff5ad44ab3f7e72d7193318065) Metadata input UI issues:
    1. After the metadata is saved, user expects the metadata to go back to "view" mode.
    1. If the user cancels editing metadata, but has added a new metadata field (or a couple) without saving, the "view" mode should reset the fields.
  1. It's possible to resize the textarea so that its width goes off-screen and the user can no longer resize it. Can we constrain the width so it can't be resized so that it goes off screen? _(see [Stack Overflow blog](http://stackoverflow.com/questions/15248804/how-to-create-a-fixed-size-twitter-bootstrap-text-area) to constrain horizontal width of resizable text area)_

D. **Mirador Viewer**
  1. Big issue with not being able to see image-specific metadata (title, description, metadata).
  1. When changing a file name/title, it doesn't seem to be reflected in Mirador, which still shows the old file name/title even after refreshing.
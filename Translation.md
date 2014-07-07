Some of you might want to change the default labels and text in the plugin to something that better suits your community.

The best way to do this is by creating your own translation file.

Here's a quick runthrough:

* Download the `bp-follow.pot` file located in the `/languages/` folder of this plugin.
* Open the POT file in your favorite translation program like PoEdit and make your changes.
    * If you're using PoEdit, you can follow steps 1-3 of this guide - http://codex.buddypress.org/getting-started/customizing/customizing-labels-messages-and-urls/#translating-with-poedit
* Once you have made your changes, save your files as `bp-follow-LOCALE.mo` and `bp-follow-LOCALE.po`.  Change `LOCALE` to your WordPress locale.  The default locale is `en_US`.  So, for most of you, your filenames should look like this: `bp-follow-en_US.mo` and `bp-follow-en_US.po`.
* Next, move these files to `/wp-content/languages/`.  If the `/languages/` folder does not exist, create it!
* Now, BP Follow should pick up your new labels.
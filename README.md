< Android Versions App (Assignment 2) >

( Features)
- RecyclerView displaying Android versions (logo, codename, version number).
- Click on any item shows a Toast: "You selected: CodeName (Version)".
- Alternating row colors for readability.
- "Add Version" button adds a new version to the end of the list .

( Project Structure )
- AndroidVersion.java: Model class (imageResId, codeName, version).
- AndroidVersionAdapter.java: RecyclerView Adapter with click handling.
- item_android_version.xml: Custom item layout (ImageView + 2 TextViews).
- activity_main.xml: RecyclerView + Add Version button.
- MainActivity.java: Populates the version list and binds the adapter.

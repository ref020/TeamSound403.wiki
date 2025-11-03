# Create File Upload Feature

# Creating the File Upload Button
For this button, I made a duplicate of the original record audio button in fragment_identify.xml, and used the file upload image found in the drawable folder

# Adding File Upload Button Animation
For the animation of the button, in identify_fragment.kt I copied over the animation from the original record button and reversed the start and end scaling of the button

# Retrieving File uri
In identifyFragment.kt, I used getContent from the ActivityResultsContracts to retrieve the uri

# File Conversion to PCM
For file conversion, I created a new utils class called FileConverter.kt that uses the android media extractor and media codec. First, the full file path is retrieved from the uri by opening a file descriptor. The conversion uses a media extractor to read the original file data and then as the file is read, the read data is queued into the codec to be decoded to raw pcm format. Each chunk is then sent to an output stream and then stored in a byte array. The audio's number of channels and sample rate is found and downsampled or converted to mono accordingly, as identification requires 16khz mono audio.

# Downsampling and conversion to mono
For downsampling, I created a dedicated function inside FileConverter.kt. It takes in the pcm audio data and its sample rate, calculates the conversion factor, and copies the bytes to a new array, skipping samples based on the conversion factor. For example, if the original sample rate were 48khz, the conversion factor is 3, so every 3 samples are copied to new array. It should be noted that since the required audio depth is 16 bit(standard across most android recorders) each sample is 2 bytes

For conversion to mono a similar idea to downsampling was followed in the same file with its own function. For each stereo sample, half of the bytes are for left channel, half are for right channel, so for each sample, the left and right are separated, and averaged together and moved to a new array. Since the number of channels is cut from 2 to 1, the new array is half the size of the original.

# Identifying Files
Once the file has been identified, the rest is handled in IdentifyViewModel.kt. The code is very similar to original recorder identifying, but the code that involves the audio recorder has been swapped for the file conversion code, and the output of the file conversion is passed to the identification function.

# Create Share Button
For creation of the share button, I added a ui button to the activity_music.xml and in musicActivity.kt, on click the program tries to get spotify url, youtube url, and search url, if all fail, an error is passed, otherwise a send intent is created and the message including url is applied and the intent is acted on. The links were grabbed using the same methods as other buttons in the music activiity

# Create Filter and Sort Buttons
# Creating Ui Dropdown
For the filter and sort dropdowns, I used the android exposed dropdown menu. In the history_fragment.xml, i added a linear layout to hold both dropdowns, and for each dropdown is a textInputLayout containing an autocomplete text box. 

# Adding ui Functionality
In history fragment, for the sort dropdown I created a list of all the options, created an adapter containing those choices, and created on click listener to show the options. When an option is selected, it checks the position in the list of choices chosen, sets the HistoryViewModel sortChoice variable to the selected option, and then runs the sort, filter, search function.

For the filter Dropdown, the process is the same except for getting the filter choices. These are always changing based on what has been identified, so we must update it whenever the history is opened. In the HistoryItemDao.kt file, I added two functions for getting each artist and year using sql queries, and then created a method to call both in HistoryViewModel.kt and combine to one list, along with a null option in case the user wants to remove the filter.

# Sorting and Filtering Logic
Fortunately, Kotlin already has methods for filtering and sorting lists of database models based on their attributes. In the HistoryViewModel.kt, I created class variables for filter type, filter choice, sort choice, and whether the sort is ascending. I created a function filterSortSearch that collects the current search query, filter type and choice, sort choice, and whether sort is ascending into one value. It first grabs all the items that align with the search query, same as before. Then it applies the .filter method based on the current filter type and choice, then does the same with the .sortedBy for sort choice. If a descending sort type was chosen, then the .reverse() method is used to reverse the order and the items are then emitted same as before. If any of the values are null(most are at the start) then that part is just skipped over and passed to the next part.

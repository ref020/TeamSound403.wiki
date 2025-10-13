# Create File Upload Feature

# Creating the File Upload Button
For this button, I made a duplicate of the original record audio button in fragment_identify.xml, and used the file upload image found in the drawable folder

# Adding File Upload Button Animation
For the animation of the button, in identify_fragment.kt I copied over the animation from the original record button and reversed the start and end scaling of the button

# Retrieving File uri
In identifyFragment.kt, I used getContent from the ActivityResultsContracts to retrieve the uri

# File Conversion to PCM
For file conversion, I created a new utils class called FileConverter.kt that uses the android media extractor and media codec. First, the full file path is retrieved from the uri by opening a file descriptor. The conversion uses a media extractor to read the original file data and then as the file is read, the read data is queued into the codec to be decoded to raw pcm format. Each chunk is then sent to an output stream to be identified.
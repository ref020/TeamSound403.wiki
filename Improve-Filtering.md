For imrpoveing the filtering, I decided to simulate a nested dropdown selection to select album artist or year and then select the chosen filter from the subcategory.

First, for the ui i created several copies of the filter dropdown in the agment_history.xml file and set visibility to gone, whenever the subcategory is chosen, it hides the top level filter dropdown by changing its visibility(from history fragment.kt) and shows the subcategory dropdown. When a item is selected from subcategory, the sub dropdown is hidden and top level is shown. A back button is added to the list of subcategory items and has the same functionality when clicked, hiding sub dropdown and showing top level again

For selection/deselection of itemss, I changed the filter string in historyViewModel to a nested list with the first item of each nested list being the filter type and the second being the choice.

Using this new filter choice list, on the click of an item, the filter dropdown text is set to the items inn the list so that the user may see what filters are active

To fix filters disappearing when song is liked I tried rerunning filterSortSearch, but it did not work, it seems the like/unlike may restart the historyViewModel


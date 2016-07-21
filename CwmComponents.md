# Introduction #

> Needs documentation update

This module includes a selection of generally-useful Wicket extension objects with few dependencies.

# Details #

The component package contains:

## Components ##
  * ApproximateDateLabel: shows a date/time with varying precision depending on how recent it is.
  * AutoGrowTextArea: a text input area that expands to accommodate the text within it.
  * BrowserInfoGatheringForm(Border): have information about the user's browser sent along with other form inputs (such as in a login form)
  * DelimitedRepeatingView: a RepeatingView for displaying a list with, say, commas in between the items.
  * FileDownloadLink: creates a download link to a byte array, for instance to download a file stored in a database.
  * Icon: simple image component with alt and title text.
  * RssFeedPanel: display recent items from an RSS feed.
  * ShyLabel, ShyMultiLineLabel, ShyContainer:  a Wicket label (or container) that will make itself invisible (rather than just empty) when it has nothing to say.
  * CwmPopupSettings:  centralizes popup window settings.  Enables application specific settings for popup windows.
  
## Models ##
  * CountModel: wraps a model of a collection and returns the count of items in the collection.
  * SingularPluralCountModel: adds a word after the count, with correct singular or plural form.
  * StringTruncatingModel: limits strings to a certain length, optionally breaking only at word boundaries and adding ellipses.
  * StringWrappingModel: adds characters to the beginning and end of its delegate model.

## Iterator Utilities ##
  * BufferedDataProviderIterator: turns a DataProvider into an Iterator.
  * IteratorTransform: apply an arbitrary function to each element of an iterator.
  * MergingIterator: interleave items from two Iterators based on a sort order.
  * PeekingIterator: adds a one-item lookahead to an Iterator.
  
## Other Utilities ##
  * UrlStreamedToString: reads the content of a URL and returns it.

Unfortunately the I found no description how the tracker stuff is managed in the database.

By study some code, take a look at the tabels in the DB and a little bit trial and error I found out:

In the DB are the folloing tables

## tiki_trackers
- trackerId (unique ID)
- name (some name for the tracker)
- description (some description)
- descriptionParsed
- created
- lastModif
- items (number of item in the tracker)

## tiki_tracker_fields
- fieldId
- trackerId
- name
- permName
- and a lot of more (not interesting for understanding the concept)

## tiki_tracker_items
- itemId
- trackerId
- created
- createdBy
- status
- lastModif
- lastModifBy

## tiki_tracker_item_fields
- itemId
- fieldId
- value

## tiki_tracker_item_attachments
dont know anything about

## tiki_tracker_item_filed_logs
dont know anything about

## tiki_tracker_options
dont know anything about
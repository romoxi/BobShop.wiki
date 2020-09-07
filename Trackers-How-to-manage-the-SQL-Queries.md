# How to fetch the trackers

## Basic query example
    $result = $tikilib->fetchall(
			"SELECT tiki_tracker_item_fields.itemId, tiki_tracker_fields.name, tiki_tracker_item_fields.value
			FROM tiki_tracker_item_fields
			LEFT JOIN tiki_tracker_fields ON tiki_tracker_fields.fieldId = tiki_tracker_item_fields.fieldId
			LEFT JOIN tiki_trackers ON tiki_trackers.trackerId = tiki_tracker_fields.trackerId
			LEFT JOIN tiki_tracker_items ON tiki_tracker_items.itemId = tiki_tracker_item_fields.itemId
			WHERE tiki_trackers.name = ?
			",
                        ["bobshop_config"]
                        
            );
    
The result array is something like that:
    
    Array ( 
    [0] => Array ( [itemId] => 5 [name] => shop_name [value] => Shop 1 ) 
    [1] => Array ( [itemId] => 5 [name] => active [value] => y ) 
    [2] => Array ( [itemId] => 5 [name] => add_to_cart_button_text [value] => Add to Cart ) 
    )

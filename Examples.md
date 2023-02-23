```sql
LET $item = RETURN (SELECT * FROM array::flatten($user.cart) WHERE product == $product_id);
UPDATE $user SET cart += {
    LET $item = IF not($item) THEN
        CREATE cart_item SET quantity = $quantity, product = $product_id, user = $user                       
    ELSE
        UPDATE $item SET quantity = $quantity
    END;
    RETURN $item.id;
};
SELECT * FROM array::flatten($user.cart) FETCH product;
```
```sql
DEFINE FIELD managers ON TABLE organisation VALUE <future> {
  LET $id = master_organisation;
  LET $inherited = SELECT managers FROM organisation WHERE id IN [$id];
  return array::union(
    $inherited[0].managers || [], 
    manager_roles || []
  );
};
```
```sql
SELECT {
    LET $data = SELECT title FROM $parent.song_book_id;
    RETURN $data[0].title;
} AS song_book_title FROM songs;
```
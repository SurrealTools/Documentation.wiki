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
### Custom Function
```sql
DEFINE FUNCTION fn::achieve(
    $user: record(user),
    $achievement: record(achievement)
) {
    LET $result = IF $auth.username != $user.name THEN
        RETURN "Not authorized to add achievement for other acount than your.";
    ELSE IF array::len((SELECT VALUE time FROM achieve WHERE in = $user AND out = $achievement)) > 0 THEN
        RETURN "You already achieve this achievement.";
    ELSE {
        RELATE $user->achieve->$achievement SET time = time::now();
        RETURN "Achievement added with success";
    }
    END;
    RETURN $result;
};
```
or even simpler:
```sql
DEFINE FUNCTION fn::achieve(
    $user: record(user),
    $achievement: record(achievement)
) {
    RETURN IF $auth.username != $user.name THEN
        RETURN "Not authorized to add achievement for other acount than your.";
    ELSE IF array::len((SELECT VALUE time FROM achieve WHERE in = $user AND out = $achievement)) > 0 THEN
        RETURN "You already achieve this achievement.";
    ELSE {
        RELATE $user->achieve->$achievement SET time = time::now();
        RETURN "Achievement added with success";
    }
    END;
};
```
### Email Validation
you could either store the regex in a variable, global param or create a custom function to validate email addresses per that regex:
```sql
DEFINE PARAM $email_regex VALUE /^[-!#$%&'*+\/0-9=?A-Z^_a-z`{|}~](\.?[-!#$%&'*+\/0-9=?A-Z^_a-z`{|}~])*@[a-zA-Z0-9](-*\.?[a-zA-Z0-9])*\.[a-zA-Z](-?[a-zA-Z0-9])+$/;

DEFINE FUNCTION fn::is::email($input: string) {
    RETURN $input = /^[-!#$%&'*+\/0-9=?A-Z^_a-z`{|}~](\.?[-!#$%&'*+\/0-9=?A-Z^_a-z`{|}~])*@[a-zA-Z0-9](-*\.?[a-zA-Z0-9])*\.[a-zA-Z](-?[a-zA-Z0-9])+$/;
};

RETURN [
    fn::is::email('not@allowed'),        -- false
    fn::is::email('i@am.allowed'),       -- true

    'without@function' = $email_regex,   -- false
    'without@a.function' = $email_regex  -- true
];
```


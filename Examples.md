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
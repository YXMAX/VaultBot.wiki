# VaultBot

---

### Main function

- Inventory Storage

  - Inventory content is encrypted using Base64 encoding
  - Base64 encoding is encrypted and compressed using the Lz4 compression algorithm

- Pickup specific Lore items

  - Listening player pickup item event
  - If the item contains a lore from config, Pickup the item

- Vault place/pickup

  - Can restrict the place and pickup event of the vault
  - Can only pickup or doing nothing at all

- Vault check (OP)

  - Support viewing the contents of vault
  - Support offlinePlayers check

- MySQL support

  - Support cross server synchronization of warehouse data and player points


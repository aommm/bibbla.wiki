### Auto-reserve
Set up tracking for a search term, and automatically place a reservation when a book matching the search term becomes available. (E.g. "reserve Harry Potter and the Cursed Child ASAP!!!")

### Auto-renewal
Auto-renew loans when they are about to expire.

Script run via cron. Fetches from bib_loan
```sql
SELECT * FROM bib_loan WHERE auto_renew = TRUE AND expires = current_date() + 1;
```
Then renews them if possible.

### SQL
```sql
CREATE TABLE bib_user (
  id SERIAL NOT NULL,
  username TEXT NOT NULL,
  password TEXT NOT NULL,
  gotlib_surname TEXT,
  gotlib_code TEXT,
  gotlib_pin TEXT
);

CREATE TABLE bib_book (
  id SERIAL NOT NULL,
  name TEXT NOT NULL,
  author TEXT NOT NULL
);

CREATE TABLE bib_loan (
  id SERIAL NOT NULL,
  user INTEGER NOT NULL REFERENCES bib_user(id),
  book INTEGER NOT NULL REFERENCES bib_book(id),
  expires DATE,
  auto_renew BOOLEAN
);
```

### Get closest library for given book
Functionality to get where the closes library is that has the given book
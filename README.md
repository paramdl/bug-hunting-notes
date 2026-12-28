# Bug hunting notes: what I found and what I learned

Bugs I checked on two public practice sites made for testers: [Restful Booker](https://restful-booker.herokuapp.com) (REST API) and [Sauce Demo](https://www.saucedemo.com) (web shop).
Both contain deliberate bugs for practice, so nothing here is a new vulnerability.

Checked on 28 December 2026. The demos can change or reset at any time.

## Summary

| # | Area | Issue | Type | Severity* |
| --- | --- | --- | --- | --- |
| 1 | API | Booking details can be read without logging in | Security | High |
| 2 | API | No limit seen on repeated wrong logins | Security | Medium |
| 3 | API | Missing field causes a server error (500) | Error handling | Medium |
| 4 | API | Negative price is accepted | Business logic | High |
| 5 | API | Check-out before check-in is accepted | Business logic | High |
| 6 | API | Invalid dates are saved as `0NaN-aN-aN` | Data quality | High |
| 7 | API | Wrong login returns 200 instead of 401 | API design | Low |
| 8 | API | Deleting a missing booking returns 405, not 404 | API design | Low |
| 9 | Web | Typing the last name changes the first name (`problem_user`) | Functional | High |
| 10 | Web | Every product shows the same image (`problem_user`) | Functional | Medium |

*Severity as if this were a real booking site or shop.

## Security

**1. Booking details can be read without logging in**
- Steps: `GET /booking`, pick any ID, then `GET /booking/{id}` with no token.
- Actual: 200, with the guest's name, price and dates.
- Expected on a real site: 401, or only the owner's bookings.
- **Learned:** change the ID and remove the login. Checking that a page loads isn't enough; also check who can load it.

**2. No limit seen on repeated wrong logins**
- Steps: send `POST /auth` with a wrong password 10 times in a row.
- Actual: the same answer all 10 times, with no block or delay.
- Expected on a real site: 429 or a delay after a few tries.
- **Learned:** 10 tries is a small sample, so I write "no limit seen in 10 tries", not "there is no limit".

## Business logic and data

**3. Missing field causes a server error**
- Steps: `POST /booking` with only `firstname`.
- Actual: 500 Internal Server Error.
- Expected: 400, with a message naming the missing field.
- **Learned:** 500 means the server failed to handle the input. Bad input should give a 4xx.

**4. Negative price is accepted**
- Steps: `POST /booking` with `"totalprice": -50`.
- Actual: 200, and the booking is created.
- Expected: 400.

**5. Check-out before check-in is accepted**
- Steps: `POST /booking` with check-in `2027-02-10` and check-out `2027-02-01`.
- Actual: 200, and the booking is created.
- Expected: 400.
- **Learned (4 and 5):** each value can look valid on its own and still make no sense. Test the rule, not only the field.

**6. Invalid dates are saved as `0NaN-aN-aN`**
- Steps: `POST /booking` with check-in `abc` and check-out `xyz`.
- Actual: 200, and both dates come back as `0NaN-aN-aN`.
- Expected: 400.
- **Learned:** read the response body. The status said success, but the data was broken.

## API design

**7. Wrong login returns 200**
- Steps: `POST /auth` with a wrong password.
- Actual: 200 with `{"reason":"Bad credentials"}`.
- Expected: 401.

**8. Deleting a missing booking returns 405**
- Steps: `DELETE /booking/{id}` with a valid token and an ID that doesn't exist.
- Actual: 405 Method Not Allowed.
- Expected: 404 Not Found.
- **Learned (7 and 8):** wrong status codes mislead the apps and monitoring that depend on them.

## Web

**9. Typing the last name changes the first name**
- Steps: log in as `problem_user`, open checkout, fill in first name, then last name.
- Actual: the last name field doesn't keep the text, and the first name changes.
- Expected: each field keeps its own value.

**10. Every product shows the same image**
- Steps: log in as `problem_user` and open the product list.
- Actual: all six products use one image.
- Expected: each product shows its own image.

Bugs 9 and 10 are automated in my [Playwright framework](https://github.com/paramdl/playwright-ts-qa-framework). The tests describe the correct behaviour and are marked as expected failures, so they alert me when a bug is fixed.

## What I learned

1. **Ask "who else can do this?"** Try every important action as a guest, a normal user and another user.
2. **A success code isn't proof.** Check the response body and the saved data.
3. **Test combinations.** Dates, prices and quantities can be valid alone and wrong together.
4. **Report only what I saw.** Write the exact steps, the actual result and how many times I tried.
5. **Rule out my own mistake first.** Check the site address, test data and script before reporting a bug.
6. **Retest every fix.** "Fixed" needs proof, and the bug may still exist in a similar place.
7. **Test only with permission**, and report real security bugs privately to the owner.

AI tools helped me with checks and writing.

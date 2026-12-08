# Penetration Test: Ari Tanner & Merleth Munoz

# Self Attacks:

## Ari Tanner

## Merleth Munoz

| Item | Result |
| --- | --- |
| Date | December 6, 2026 |
| Target | https://pizza.329devopsmmunoz.click/ |
| Classification | Password Attacks |
| Severity | 3 |
| Description | Access Admin level through an empty password body since only client checks if the text field is not empty |
| Images | ![img](./images/self-attacks/merleth/admin_request.png) ![img](./images/self-attacks/merleth/inside%20admin.png) |
| Corrections | Enforce password validation in backend |

| Item | Result |
| --- | --- |
| Date | December 6, 2026 |
| Target | https://pizza.329devopsmmunoz.click/ |
| Classification | Parameter Tampering |
| Severity | 2 |
| Description | Changed price of pizza in the request body so anyone with the neccessary knowledge could get free pizzas |
| Images | ![img](./images/self-attacks/merleth/menu_price.png) ![img](./images/self-attacks/merleth/price_change.png) |
| Corrections | Make backend compare prices directly from the menu |

| Item | Result |
| --- | --- |
| Date | December 6, 2026 |
| Target | https://pizza.329devopsmmunoz.click/ |
| Classification | Session Highjacking|
| Severity | 3 |
| Description | If somehow a user gets a hold of the admin's token, someone can use it to login to their account |
| Images | ![img](./images/self-attacks/merleth/admin-page.png)|
| Corrections | hard to correct but I added so that now tokens expire |

| Item | Result |
| --- | --- |
| Date | December 7, 2026 |
| Target | https://pizza.329devopsmmunoz.click/ |
| Classification | Password Attacks |
| Severity | 3 |
| Description | Enter admin page through default password |
| Images | ![img](./images/self-attacks/merleth/admin-password.png)![img](./images/self-attacks/merleth/admin-password-page.png)|
| Corrections |  Update password for it to be stronger |

| Item | Result |
| --- | --- |
| Date | December 7, 2026 |
| Target | https://pizza.329devopsmmunoz.click/ |
| Classification | Broken Access Control |
| Severity | 3-4 |
| Description | Anyone can delete a franchise if they know the edpoint|
| Images | ![img](./images/self-attacks/merleth/franchise-before-delete.png) ![img](./images/self-attacks/merleth/franchise-after-delete.png)|
| Corrections |  Added to need a token and having an admin role in order to delete the franchise|

# Peer Attacks

## Ari Tanner

## Merleth Munoz

| Item | Result |
| --- | --- |
| Date | December 7, 2026 |
| Target | https://pizza.ari329.click |
| Classification | Broken Access Control |
| Severity | 3-4 |
| Description | Was able to delete franchise without logging in as admin. Or at all |
| Images | ![img](./images/peer/merleth/before%20franchise.png) ![img](./images/peer/merleth/delete%20franchise%20script.png)|
| Corrections | Ensure only admin can delete a franchise |

| Item | Result |
| --- | --- |
| Date | December 7, 2026 |
| Target | https://pizza.ari329.click |
| Classification | Settion Highjacking |
| Severity | 2 |
| Description | If someone gets the token of another person, they might use it to purchase using their token |
| Images | ![img](./images/peer/merleth/order-stolen-token.png) ![img](./images/peer/merleth/who-stole-token.png)|
| Corrections | Perhaps a 2 factor verification where the user needs to provide their password before ordering. Another solution might that, at loging, the browser creates a private key and the server binds the token with the public key and every request creates a signature with the key. This might chage the code quite a bit though |

| Item | Result |
| --- | --- |
| Date | December 7, 2026 |
| Target | https://pizza.ari329.click |
| Classification | Password attacks |
| Severity | 0 |
| Description | Tried access admin level with empty password body |
| Images | ![img](./images/peer/merleth/empty-pass-body.png) ![img](./images/peer/merleth/empty-pass-error.png)|
| Corrections | None |

| Item | Result |
| --- | --- |
| Date | December 7, 2026 |
| Target | https://pizza.ari329.click |
| Classification | Parameter Tampering |
| Severity | 0 |
| Description | If someone changed the price in request body of an order, the order is not affected |
| Images | ![img](./images/peer/merleth/peer-attack-price.png) ![img](./images/peer/merleth/price-attack-fail.png)|
| Corrections | None |

| Item | Result |
| --- | --- |
| Date | December 7, 2026 |
| Target | https://pizza.ari329.click |
| Classification | Password Attack |
| Severity | 0 |
| Description | Can't access admin account with default password |
| Images | ![img](./images/peer/merleth/admin-default-pass.png)|
| Corrections | None |



# Learnings

Something that we both learned by doing this assigment is that there is more about securing a website that we orignially thought. Specifically how intercepting a request might look like, SLQ injections, and securing login in both fontend and backend. It is important to do penetration testing in your own websites to ensure basic security, and we also learned the value of having a trusted peer also doing a penetration test, as they can see vulnerabilities that you did not. In this assimgnet we learned the value of developing the software with a defensive mindset in order to prioritize web security at the very begining of development. 
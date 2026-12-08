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
| Images | ![img](./images/admin_request.png) ![img](./images/inside%20admin.png) |
| Corrections | Enforce password validation in backend |

| Item | Result |
| --- | --- |
| Date | December 6, 2026 |
| Target | https://pizza.329devopsmmunoz.click/ |
| Classification | Parameter Tampering |
| Severity | 2 |
| Description | Changed price of pizza in the request body so anyone with the neccessary knowledge could get free pizzas |
| Images | ![img](./images/menu_price.png) ![img](./images/price_change.png) |
| Corrections | Make backend compare prices directly from the menu |

| Item | Result |
| --- | --- |
| Date | December 6, 2026 |
| Target | https://pizza.329devopsmmunoz.click/ |
| Classification | Session Highjacking|
| Severity | 3 |
| Description | If somehow a user gets a hold of the admin's token, someone can use it to login to their account |
| Images | ![img](./images/admin-page.png)|
| Corrections | hard to correct but I added so that now tokens expire |

| Item | Result |
| --- | --- |
| Date | December 6, 2026 |
| Target | https://pizza.329devopsmmunoz.click/ |
| Classification | |
| Severity |  |
| Description | |
| Images | |
| Corrections |  |

| Item | Result |
| --- | --- |
| Date | December 6, 2026 |
| Target | https://pizza.329devopsmmunoz.click/ |
| Classification | |
| Severity |  |
| Description | |
| Images | |
| Corrections |  |

# Peer Attacks

##

##

# Learnings
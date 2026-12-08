# Penetration Test: Ari Tanner & Merleth Munoz

# Self Attacks:

## Ari Tanner

| Item | Result |
| --- | --- |
| Date | December 7, 2026 |
| Target | https://pizza.ari329.click/ |
| OWASP Classification | Broken Access Control/Identification and Authentication Failures |
| Severity | 3 |
| Description | I used an intruder attack to try different passwords, and discovered that a blank password worked. This means I am able to access the admin account as long as I know the admin email, which has negative repurcussions such as adding/modifying/deleting users and franchises. |
| Images | ![The password intruder attack, where a blank password worked](./images/self-attacks/ari/passwordIntruderAttack1.png) ![The password intruder attack, where a blank password worked](./images/self-attacks/ari/passwordIntruderAttack2.png) |
| Corrections | I enforced password validation in backend, particularly ensuring that no blank passwords are allowed. |

| Item | Result |
| --- | --- |
| Date | December 7, 2026 |
| Target | https://pizza.ari329.click/ |
| OWASP Classification | Cryptographic Failures |
| Severity | 1 |
| Description | I used the proxy to grab my auth token and decoded it as hex. It reveals the vendor's id and name, which could be sensitive information that should not be revealed, as this information is not readily available to a normal user on the website (see decoded message below). |
| Images | ![Find auth token](./images/self-attacks/ari/decodeAuthToken1.png) ![Decode auth token](./images/self-attacks/ari/decodeAuthToken2.png) |
| Corrections | Add a second hashing so it is harder to decode the token. |

The decoded message:
```
00000000	7b	22	69	61	74	22	3a	31	37	39	36	36	37	33	39	37	{"iat":179667397
00000010	34	2c	22	65	78	70	22	3a	31	37	39	36	37	36	30	33	4,"exp":17967603
00000020	37	34	2c	22	69	73	73	22	3a	22	63	73	33	32	39	2e	74,"iss":"cs329.
00000030	63	6c	69	63	6b	22	2c	22	61	6c	67	22	3a	22	52	53	click","alg":"RS
00000040	32	35	36	22	2c	22	6b	69	64	22	3a	22	4f	53	70	5f	256","kid":"OSp_
00000050	78	57	38	65	33	79	30	36	4d	4a	4b	76	48	79	6f	6c	xW8e3y06MJKvHyol
00000060	44	56	4c	69	76	57	5f	68	67	4d	6c	61	70	56	52	51	DVLivW_hgMlapVRQ
00000070	51	50	56	77	62	63	45	22	7d	2e	7b	22	76	65	6e	64	QPVwbcE"}.{"vend
00000080	6f	72	22	3a	7b	22	69	64	22	3a	22	61	6e	74	61	6e	or":{"id":"antan
00000090	6e	65	72	22	2c	22	6e	61	6d	65	22	3a	22	41	72	69	ner","name":"Ari
000000a0	20	54	61	6e	6e	65	72	22	7d	2c	22	64	69	6e	65	72	 Tanner"},"diner
000000b0	22	3a	7b	22	69	64	22	3a	32	2c	22	6e	61	6d	65	22	":{"id":2,"name"
000000c0	3a	22	70	69	7a	7a	61	20	64	69	6e	65	72	22	2c	22	:"pizza diner","
000000d0	65	6d	61	69	6c	22	3a	22	64	40	6a	77	74	2e	63	6f	email":"d@jwt.co
000000e0	6d	22	7d	2c	22	6f	72	64	65	72	22	3a	7b	22	69	74	m"},"order":{"it
000000f0	65	6d	73	22	3a	5b	7b	22	6d	65	6e	75	49	64	22	3a	ems":[{"menuId":
00000100	31	2c	22	64	65	73	63	72	69	70	74	69	6f	6e	22	3a	1,"description":
00000110	22	56	65	67	67	69	65	22	2c	22	70	72	69	63	65	22	"Veggie","price"
00000120	3a	30	2e	30	30	33	38	7d	5d	2c	22	73	74	6f	72	65	:0.0038}],"store
00000130	49	64	22	3a	22	31	22	2c	22	66	72	61	6e	63	68	69	Id":"1","franchi
00000140	73	65	49	64	22	3a	31	2c	22	69	64	22	3a	31	30	35	seId":1,"id":105
00000150	35	7d	7d	2e	46	c5	58	14	73	64	e3	7e	c0	c3	52	d6	5}}.FÅXsdã~ÀÃRÖ
00000160	80	eb	d5	79	37	8c	4c	5e	cc	c0	60	23	2a	32	c9	c6	ëÕy7L^ÌÀ`#*2ÉÆ
00000170	0a	0c	35	6a	aa	45	78	50	a8	f5	65	85	23	c4	cc	ae	
5jªExP¨õe#ÄÌ®
00000180	dc	8e	28	74	39	6a	2d	93	0c	13	3c	f9	f0	65	5a	09	Ü(t9j-<ùðeZ	
00000190	f5	2f	2c	b0	6e	50	7b	dc	89	66	c9	2d	b0	01	b8	15	õ/,°nP{ÜfÉ-°¸
000001a0	61	6e	f2	b6	a9	d7	1a	b7	59	57	88	d0	5b	77	f1	55	anò¶©×·YWÐ[wñU
000001b0	60	98	e2	14	c0	42	2a	2d	49	e0	47	8e	ed	0d	a2	79	`âÀB*-IàGí
¢y
000001c0	60	71	ea	7c	88	68	3b	2e	b2	b4	35	9e	9e	ec	0b	9d	`qê|h;.²´5ì
000001d0	eb	2a	a8	c6	6e	40	eb	bd	e1	f1	94	e7	56	bc	df	7d	ë*¨Æn@ë½áñçV¼ß}
000001e0	5d	0d	f0	2d	45	4a	70	6f	6a	30	67	73	30	4c	50	70	]
ð-EJpoj0gs0LPp
000001f0	6d	41	69	6e	58	69	73	42	4e	79	54	33	56	74	6a	4c	mAinXisBNyT3VtjL
00000200	53	5f	68	4a	77	67	77	79	43	73	54	30	70	6d	42	68	S_hJwgwyCsT0pmBh
00000210	6d	6f	61	32	55	33	46	4d	75	4c	63	5f	30	20	38	8f	moa2U3FMuLc_0 8
00000220	c4	29	2d	9a	86	c2	ef	0e	4f	1d	53	67	5c	e4	a8	5f	Ä)-ÂïOSg\ä¨_
00000230	75	32	32	70	73	30	61	51	71	4b	57	6c	42	4d	79	65	u22ps0aQqKWlBMye
00000240	30	62	65	6a	31	52	59	39	44	46	62	41	79	4f	55	61	0bej1RY9DFbAyOUa
00000250	49	57	53	59	7a	42	38	53	57	72	53	31	39	75	76	67	IWSYzB8SWrS19uvg
00000260	67	6e	41	47	51	74	53	75	4e	54	72	7a	4b	42	52	4a	gnAGQtSuNTrzKBRJ
00000270	6b	62	35	4a	68	61	49	4a	47	51	4c	46	39	6b	35	57	kb5JhaIJGQLF9k5W
00000280	74	76	39	4b	49	6f	55	69	61	66	68	37	4d	44	48	64	tv9KIoUiafh7MDHd
00000290	56	32	57	6b	67	66	34	36	66	38	55	53	37	79	6e	4f	V2Wkgf46f8US7ynO
000002a0	45	53	4f	4a	48	35	31	55	57	32	34	71	56	63	6f	57	ESOJH51UW24qVcoW
000002b0	74	63	41	61	52	33	61	69	74	74	6b	59	78	61	56	61	tcAaR3aittkYxaVa
000002c0	7a	4c	4d	4d	61	2d	7b	22	61	6c	67	22	3a	22	48	53	zLMMa-{"alg":"HS
000002d0	32	35	36	22	2c	22	74	79	70	22	3a	22	4a	57	54	22	256","typ":"JWT"
000002e0	7d	2e	7b	22	69	64	22	3a	32	2c	22	6e	61	6d	65	22	}.{"id":2,"name"
000002f0	3a	22	70	69	7a	7a	61	20	64	69	6e	65	72	22	2c	22	:"pizza diner","
00000300	65	6d	61	69	6c	22	3a	22	64	40	6a	77	74	2e	63	6f	email":"d@jwt.co
00000310	6d	22	2c	22	72	6f	6c	65	73	22	3a	5b	7b	22	72	6f	m","roles":[{"ro
00000320	6c	65	22	3a	22	64	69	6e	65	72	22	7d	5d	2c	22	69	le":"diner"}],"i
00000330	61	74	22	3a	31	37	39	36	36	37	33	38	38	32	7d	2e	at":1796673882}.
00000340	47	68	38	5f	9c	39	a0	2d	0e	b5	42	54	77	37	98	00	Gh8_9 -µBTw7
```

| Item | Result |
| --- | --- |
| Date | December 7, 2026 |
| Target | https://pizza.ari329.click/ |
| OWASP Classification | Software Supply Chain |
| Severity | 1 |
| Description | My proxy attack revealed that the website is using Express, which has known vulnerabilities that could be exploited by hackers. |
| Images | ![Express is revealed in the proxy](./images/self-attacks/ari/proxyExpress.png) |
| Corrections | I hid Express from the headers with `app.disable('x-powered-by');` |

| Item | Result |
| --- | --- |
| Date | December 7, 2026 |
| Target | https://pizza.ari329.click/ |
| OWASP Classification | Insecure Design |
| Severity | 3 |
| Description | I intercepted my user buying a pizza and successfully purchased a pizza for negative bitcoin, which means my user earned money off of the pizza purchase. |
| Images | ![Intercept the purchase to gain bitcoin](./images/self-attacks/ari/buyIntercept1.png) ![Intercept the purchase to gain bitcoin](./images/self-attacks/ari/buyIntercept2.png) |
| Corrections | I now get the pizza price from my stored number in the database, rather than the request I recieve. |

| Item | Result |
| --- | --- |
| Date | December 7, 2026 |
| Target | https://pizza.ari329.click/ |
| OWASP Classification | Identification and Authentication Failures |
| Severity | 0 |
| Description | I took an auth token from a different user and attempted to intercept my own pizza purchase with it to have it charge someone else's account. However, this attack was not successful, as the auth token was not valid by that point. This shows that my website does correctly validate authentication (at least in this case). |
| Images | ![Steal auth token attempt](./images/self-attacks/ari/stealAuth1.png) ![Steal auth token attempt](./images/self-attacks/ari/stealAuth2.png) |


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

| Item | Result |
| --- | --- |
| Date | December 7, 2026 |
| Target | https://pizza.329devopsmmunoz.click/ |
| Classification | Broken Access Control/Identification and Authentication Failures |
| Severity | 0 |
| Description | I used an intruder attack to try different passwords, including a blank password, and it did not work. I tried to log in as an admin (trying a@jwt.com and admin@jwt.com) but I could not find any passwords. I also tried to log into the account I created just to see if a blank password would work and I just needed to find the admin email, but the blank password still did not work. |
| Images | ![400 status code](./images/peer/ari/400StatusCode.png) |

| Item | Result |
| --- | --- |
| Date | December 7, 2026 |
| Target | https://pizza.329devopsmmunoz.click/ |
| Classification | Cryptographic Failures |
| Severity | 0 |
| Description | I tried to decode the auth token as if it was hex and I did not find any meaningful words in it. I tried other options as well, including on the hex-decoded token, and could not find any information from it. |
| Images | ![Decode failure](./images/peer/ari/decode.png) |

| Item | Result |
| --- | --- |
| Date | December 7, 2026 |
| Target | https://pizza.329devopsmmunoz.click/ |
| Classification | Software Supply Chain |
| Severity | 1 |
| Description | I was able to reveal that Merleth used Express as a framework, which has known vulnerabilities that could be exploited by hackers. |
| Images | ![Express](./images/peer/ari/express.png) |

| Item | Result |
| --- | --- |
| Date | December 7, 2026 |
| Target | https://pizza.329devopsmmunoz.click/ |
| Classification | Insecure Design |
| Severity | 0 |
| Description | I tried to purchase a pizza for negative bitcoin, but it still purchased for the regular price. I also tried to purchase a pizza for zero bitcoin to no avail. |
| Images | ![Change cost](./images/peer/ari/changeCost1.png) ![Change cost](./images/peer/ari/changeCost2.png) |

| Item | Result |
| --- | --- |
| Date | December 7, 2026 |
| Target | https://pizza.329devopsmmunoz.click/ |
| Classification | Identification and Authentication Failures |
| Severity | 0 |
| Description | I took an auth token from a different user and attempted to intercept my own pizza purchase with it to have it charge someone else's account. However, this attack was not successful. |
| Images | ![Steal Auth](./images/peer/ari/stealAuth1.png) ![Steal Auth](./images/peer/ari/stealAuth2.png) |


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



# Summary of Learnings:

Something that we both learned by doing this assigment is that there is more about securing a website that we orignially thought. Specifically how intercepting a request might look like, SLQ injections, and securing login in both fontend and backend. It is important to do penetration testing in your own websites to ensure basic security, and we also learned the value of having a trusted peer also doing a penetration test, as they can see vulnerabilities that you did not. In this assimgnet we learned the value of developing the software with a defensive mindset in order to prioritize web security at the very begining of development. 
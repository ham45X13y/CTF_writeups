## Trusted PDF Challenge

**Category: Web**   
**Description:** This PDF formatting website is amazing, you can export documents free of charge. It should be safe and secure as well, i think!?


--- 
### Enumeration
The challenge presents us with a website and its code, accordingly. On it, we can export PDFs from Markdown code we write into the website. 

First, we get an overview of the website
![Website](website.png)

When we generate the website, we get the following pdf: 
![Website](overview.png)

From the code we see, that we somehow need to access the ```/admin``` page from internal ressources to get the flag:

```
def is_local_request() -> bool:
    return request.remote_addr in ("127.0.0.1", "::1")
```
```
@app.get("/admin")
def admin():
    if not is_local_request():
        abort(403)

    try:
        with open(FLAG_PATH, "r", encoding="utf-8") as f:
            flag = f.read().strip()
    except FileNotFoundError:
        flag = "CTFkom{f1l3_n07_f0und}"

    return f""" ... {flag} ..."""
```

### Solution
The key idea here is to embed HTML and render it. When we use JavaScript, we can see how it is rendered on the final PDF-page, but not in the live preview.

![Website](script2.png)

The final pdf:
![Website](script.png)


We can do the same thing using an HTML iframe with this code:
```
<iframe src="http:127.0.0.1:23133/admin></iframe>
```
Then we get this pdf:
![Website](Admin_panel.png)

We see that the iframe is not big enough, but we can change the HTML code to increase its size.

```
<iframe src="http:127.0.0.1:23133/admin" height="500" width="500"></iframe>
```


![Website](solution.png)

### Further Information and Mitigation
This vulnerability is called Server-side-request-forgery (SSRF) and usually leads to quite high-risk vulnerabilities, further reading [here](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html). Essentially, we can make the server send requests for us, bypassing for example firewalls and restrictions to internal services, such as databases. There is a great writeup from another, little bit harder challenge [here](https://forbytten.gitlab.io/blog/htb-trap-track/), which also utilizes SSRF as main entry point.

There are multiple possible mitigations, some of which work better than others. The first one that comes to mind is a black-list of denying requests to the internal network. One has to be careful with those, because they might be incomplete or allow bypassing, making the mitigation useless. Another more secure solution, is to deny all requests, but this also hinders functionallity of the application. This shows, why such vulnerability is tricky to handle.



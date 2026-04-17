# 🔌 What Are APIs?

> **⚠️ FOUNDATIONAL EXTRA** — Supporting background material, not a core AZ-900 exam objective.

---

## Simple Explanation

An **API (Application Programming Interface)** is a set of rules that lets two pieces of software talk to each other. It defines *what you can ask for*, *how to ask for it*, and *what you'll get back*.

> **Analogy:** A restaurant menu is an API. You (the client) look at the menu (the API documentation), place an order (make a request), and the kitchen (the server) prepares your food (processes the request) and delivers it (sends a response). You don't need to know how the kitchen works — you just need to know how to read the menu.

---

## REST APIs

Most cloud APIs are **REST (Representational State Transfer)** APIs. They communicate over HTTP — the same protocol your browser uses.

### HTTP Methods

| Method | Action | Real-World Equivalent | Azure Example |
|--------|--------|----------------------|---------------|
| **GET** | Read/retrieve data | Checking your bank balance | List all VMs in a resource group |
| **POST** | Create new data | Depositing a check | Create a new storage account |
| **PUT** | Update/replace data | Updating your address | Change a VM's configuration |
| **DELETE** | Remove data | Closing an account | Delete a resource group |

### How a Request Looks

```
Client sends:   GET https://management.azure.com/subscriptions/.../resourceGroups
Headers:        Authorization: Bearer <token>
Server returns: HTTP 200 OK
                { "value": [ { "name": "my-resource-group", ... } ] }
```

The response is almost always **JSON** — a structured text format that's easy for both humans and computers to read.

---

## APIs in Azure: Why This Matters

Everything in Azure is API-driven. When you click "Create VM" in the Azure portal, behind the scenes the portal is sending an API request to **Azure Resource Manager (ARM)**.

```
Azure Portal  ──┐
Azure CLI     ──┤──→  ARM REST API  ──→  Azure Resources
PowerShell    ──┤
SDKs          ──┘
```

This is why you can manage Azure from so many different tools — they all call the same underlying API. Understanding this helps you grasp:

- Why ARM is the common management layer
- Why ARM templates work (they describe the API calls declaratively)
- Why CLI and PowerShell can do everything the portal can
- Why Azure has SDKs for Python, .NET, Java, etc. (they wrap the REST API)

---

## Key API Concepts for Cloud

| Concept | What It Means |
|---------|--------------|
| **Endpoint** | The URL you send requests to (e.g., `management.azure.com`) |
| **Authentication** | Proving who you are (usually via a token from Entra ID) |
| **Authorization** | Whether you have permission for the requested action (RBAC) |
| **Rate limiting** | APIs limit how many requests you can make per minute |
| **Status codes** | 200 = success, 201 = created, 400 = bad request, 401 = unauthorized, 404 = not found, 500 = server error |

---

[← Previous: Virtualization and Containers](virtualization-and-containers.md) | [Next: DevOps and CI/CD →](devops-and-cicd.md)

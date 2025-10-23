# Init

```bash
pnpm i
pnpm dev
```

# Dev

`curl http://localhost:3000/ax/foo`: This responds with our apps 404 page:

<img width="901" height="587" alt="image" src="https://github.com/user-attachments/assets/75ce4967-5c7c-4da6-b67f-62b9fa00456f" />

# Prod 

`curl http://localhost:3000/ax/foo`: Responds with axiom's 404 page:

<img width="904" height="1094" alt="image" src="https://github.com/user-attachments/assets/194fd65f-ea84-49ce-a69f-ff57475c1b41" />

# Conclusion

Nitro proxy works in prod but not dev

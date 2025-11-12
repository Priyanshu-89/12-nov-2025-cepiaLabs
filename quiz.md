# React js Assignment - Quiz and short questions

## Multiple Choice Questions

 
**1. Which library is commanly used for mavigation in React Applications?**

*b) React Router DOM*

**2. What is the purpose of `<BrowserRouter>`?**

*b) Enables routing and keeps UI in sync with URL*

**3. Which hook is used to navigate programmatically in React Router v6?**

*c) useNavigate*

**4. Which component is used to define individual routers?**

*c) `<Route>`*

**5. What does `<NavLink>` do differently from `<Link>`?**

*b) Applies an "active" class to the current link*

**6. How do you handle undefined routes in React Router DOM?**

*b) Using `<Route path="*">`*

**7. What hook helps you access URL parameters like `/user/:id`?**

*c) useParams*

**8. What is the correct way to nest routes inseide a parent route?**

*b) By placing `<Route>` elements inside another `<Route>`*

**9.What does the `useLocation()` hook return?**

*c) Information about the current URL (pathname, seatch, hash)*

**10. What is one advantage of client-side routing in React apps?**

*c) Navigation occurs without full page reload*

---

## Short Answer Questions 

1. **What is the difference between `<Link>` and `<NavLink>` in React Router?**  
   - `<Link>` is used for navigation without reloading the page.  
   - `<NavLink>` does the same but also adds an `"active"` class to the link when its route is active.

2. **Explain the purpose of the `useNavigate()` hook.**  
   - `useNavigate()` allows programmatic navigation between routes in React Router v6.

3. **What are dynamic routes in React Router? Give an example.**  
   - Dynamic routes use parameters to make the URL flexible.  
   - Example:  
     ```jsx
     <Route path="/user/:id" element={<User />} />
     ```

4. **How can you handle undefined or invalid routes in React?**  
   - By adding a wildcard route at the end:  
     ```jsx
     <Route path="*" element={<NotFound />} />
     ```
5. **What is the use of the `useParams()` hook?**  
   - `useParams()` retrieves route parameters from the URL.  
     Example: For `/user/10`, `useParams()` returns `{ id: "10" }`.
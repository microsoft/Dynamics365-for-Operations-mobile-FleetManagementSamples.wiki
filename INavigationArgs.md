```javascript
interface INavigationArgs {
    to: string;
    params: NavigationOptions;
    options?: any;
    replace?: boolean; //This removes current view firing navigation from navigation history stack
}
```
This is a typescript interface.
```javascript
interface INavigationArgs {
    to: string;
    params: NavigationOptions;
    options?: any;
    replace?: boolean; //This removes current view firing navigation from navigation history stack
}
```
Where NavigationOptions is a [partial interface](https://www.typescriptlang.org/docs/handbook/advanced-types.html) of IPageOptions containing the following (optional) properties:
```javascript
export interface IPageOptions {
    appId: string;
    pageId?: string;
    pageContext?: string;
    filter?: DataFilter;
    design?: any;
    /** If true page is editable (ex. task page) */
    isEditable?: boolean;
    jobInstanceId?: string;
    readOptions?: IReadOptions;

}
```
# Unit Test
![](https://github.com/Md-Sakhawat-Hossain/eCommerce/blob/jahin_tasnim/Screenshot%20(78).png)
![](https://github.com/Md-Sakhawat-Hossain/eCommerce/blob/jahin_tasnim/Screenshot%20(81).png)
![](https://github.com/Md-Sakhawat-Hossain/eCommerce/blob/jahin_tasnim/Screenshot%20(82).png)

![](https://github.com/Md-Sakhawat-Hossain/eCommerce/blob/nusrat_jahan/Screenshot%20(499).png)![](https://github.com/Md-Sakhawat-Hossain/eCommerce/blob/nusrat_jahan/Screenshot%20(495).png)![](https://github.com/Md-Sakhawat-Hossain/eCommerce/blob/nusrat_jahan/Screenshot%20(496).png)![](https://github.com/Md-Sakhawat-Hossain/eCommerce/blob/nusrat_jahan/Screenshot%20(497).png)

![](https://github.com/Md-Sakhawat-Hossain/eCommerce/blob/khalid_hasan/Screenshot%20(47).png)
![](https://github.com/Md-Sakhawat-Hossain/eCommerce/blob/khalid_hasan/Screenshot%20(48).png)
![](https://github.com/Md-Sakhawat-Hossain/eCommerce/blob/khalid_hasan/Screenshot%20(49).png)
# Unit Test

**Using jest**

![](https://user-images.githubusercontent.com/94476719/147860281-c52156fb-59d0-42c5-95a9-9e0cfbd33a34.PNG)
![](https://user-images.githubusercontent.com/94476719/147860278-8fc50852-8561-4c02-9531-48737fc6fa74.PNG)
![](https://user-images.githubusercontent.com/94476719/147860278-8fc50852-8561-4c02-9531-48737fc6fa74.PNG)
![](https://user-images.githubusercontent.com/94476719/147860275-81dfdf52-d256-428a-aa27-d1026ec1466b.PNG)
![](https://user-images.githubusercontent.com/94476719/147860268-49c44c1b-9231-456e-bce5-22ff1343f17f.PNG)

**Testing source**

```import React from 'react';
import renderer from 'react-test-renderer';
import Link from '../Link.react';

test('Link changes the class when hovered', () => {
  const component = renderer.create(
    <Link page="http://www.facebook.com">Facebook</Link>,
  );
  let tree = component.toJSON();
  expect(tree).toMatchSnapshot();

  // manually trigger the callback
  tree.props.onMouseEnter();
  // re-rendering
  tree = component.toJSON();
  expect(tree).toMatchSnapshot();

  // manually trigger the callback
  tree.props.onMouseLeave();
  // re-rendering
  tree = component.toJSON();
  expect(tree).toMatchSnapshot();
});
```

```
 "dependencies": {
    "react": "<current-version>",
    "react-dom": "<current-version>"
  },
  "devDependencies": {
    "@babel/preset-env": "<current-version>",
    "@babel/preset-react": "<current-version>",
    "babel-jest": "<current-version>",
    "jest": "<current-version>",
    "react-test-renderer": "<current-version>"
  },
  "scripts": {
    "test": "jest"
  }
```

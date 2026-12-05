# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: pom.spec.ts >> E2E@sanity
- Location: tests\pom.spec.ts:32:1

# Error details

```
Test timeout of 5000ms exceeded while running "beforeEach" hook.
```

```
Error: page.goto: Target page, context or browser has been closed
Call log:
  - navigating to "https://www.saucedemo.com/", waiting until "load"

```

# Test source

```ts
  1  | import { expect ,test } from "../fixtures/fixtures";
  2  | import loginPage from "./pages/LoginPage/loginPage";
  3  | import productPage from "./pages/productPage/productPage";
  4  | import * as testData from "./TestData/testData.json";
  5  | 
  6  | let page ;
  7  | let loginPageObj;
  8  | let productPageObj;
  9  | 
  10 | test.beforeAll(async()=>{
  11 | 
  12 | } )
  13 | 
  14 | test.beforeEach(async({browser})=>{
  15 |      page = await browser.newPage();
  16 |      loginPageObj=  new loginPage(page);
  17 |      productPageObj =  new productPage(page);
> 18 |     await page.goto('https://www.saucedemo.com/');
     |                ^ Error: page.goto: Target page, context or browser has been closed
  19 |     
  20 | } )
  21 | 
  22 | test.afterEach(async({})=>{
  23 |      await page.close();
  24 |     
  25 | } )
  26 | 
  27 | test.afterAll(async()=>{
  28 |     
  29 | } )
  30 | 
  31 | 
  32 | test ('E2E@sanity', async({ })=>{
  33 | 
  34 |     
  35 |      await loginPageObj.enterUsername(testData.username);
  36 |      await loginPageObj.enterPassword(testData.password);
  37 |      await loginPageObj.takeScreenShot('./test/screenshots/login.png');
  38 |      await loginPageObj.clickOnLoginButton();
  39 |       await productPageObj.takeScreenShot('./test/screenshots/product.png');
  40 |      await productPageObj.clickOnItem();
  41 |      await productPageObj.clickOnCartBtn();
  42 |      await productPageObj.takeScreenShot('./test/screenshots/cart.png');
  43 |     
  44 | 
  45 | 
  46 | }
  47 | 
  48 | )
  49 | 
```
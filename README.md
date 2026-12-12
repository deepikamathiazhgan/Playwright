import { test, expect } from '@playwright/test';

test('Verify successful login with valid credentials', async ({ page }) => {
    await page.goto('https://d1lhbzda45up12.cloudfront.net/');
    await page.locator('#username').fill('Instructor');
    await page.locator('#password').fill('Demo@1234');
    await page.getByRole('button', { name: /login|sign in/i }).click();
    await expect(page).toHaveURL(/dashboard/i);

});

Verify the error message when invalid credentials are provided.

import { test, expect } from '@playwright/test';

test('Verify error message with invalid credentials', async ({ page }) => {

    await page.goto('https://d1lhbzda45up12.cloudfront.net/');
    await page.locator('#username').fill('wronguser');
    await page.locator('#password').fill('wrong123');
    await page.getByRole('button', { name: /login|sign in/i }).click();
    await expect(page.getByText(/invalid|incorrect|failed/i)).toBeVisible();

});

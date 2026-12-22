# Launch and Navigation

Applications and websites: [Test Data](../test_data.md).

## Opening a website on first launch

### Steps

1. Launch Vanadium for the first time.
2. Complete the welcome screen if it appears.
3. Enter the HTTPS address of a website and open it.

### Expected Result

- The website opens at the entered address.

---

## Searching and entering an address

### Steps

1. Enter a search query in the address bar and search.
2. Enter the full URL of a website in the address bar and open it.

### Expected Result

- Search results for the entered query are displayed.
- Entering a URL opens the corresponding website.

---

## Navigation after a redirect

### Preconditions

- Page A contains a link to page B, which redirects to page C.

### Steps

1. Open page A.
2. Follow the link to page B.
3. Go back.
4. Go forward.
5. Reload the page.

### Expected Result

- After the redirect, the address and content of page C are displayed.
- Going back opens page A.
- Going forward and reloading opens page C.

---

## Stopping page loading

### Steps

1. Open a website with a link to a slow-loading page.
2. Follow the link.
3. Stop loading the page.
4. Open another website.

### Expected Result

- The first page stops loading.
- The other website opens.

---

## Finding text on a page

### Steps

1. Open a page where the same word occurs several times.
2. Select `Find in page`.
3. Enter the word and navigate between matches.
4. Enter a word that does not appear on the page.

### Expected Result

- Matching text is highlighted.
- Navigation between matches works.
- No matches are displayed for the absent word.

---

## Mobile and desktop versions of a website

### Steps

1. Open a website whose mobile version differs from its desktop version.
2. Enable `Desktop site`.
3. Disable `Desktop site`.

### Expected Result

- The desktop version of the website is displayed when the setting is enabled.
- Disabling the setting restores the mobile version without restarting the browser.

---

## Copying the page address

### Steps

1. Open a website using a URL with parameters and a fragment.
2. Copy the address from the address bar.
3. Paste the copied address into a text field without submitting it.

### Expected Result

- The full URL is copied, including its parameters and fragment.

---

## Opening a link to a page section

### Steps

1. Open a page with a table of contents whose links lead to sections of the same page.
2. Follow a link from the table of contents to one of the sections.
3. Copy the current URL.
4. Open the copied address in a new tab.

### Expected Result

- Both tabs display the specified section of the page.
- The copied URL retains the fragment pointing to the section.

---

## Opening a website with an internationalized domain name

### Preconditions

- Websites with domain names containing non-Latin characters or letters with diacritics are available.
- The Punycode addresses of these websites are known.
- Example addresses: [Test Data](../test_data.md#internationalized-domain-names).

### Steps

1. Open a website using its Unicode address.
2. Open the same website using its Punycode address.
3. Compare the pages that open.
4. Repeat for other writing systems, including right-to-left scripts.

### Expected Result

- Both address formats open the same website.
- The address is displayed correctly according to the browser's security rules.

---

## Bookmark suggestions in the address bar

### Steps

1. Bookmark a page with a unique title.
2. Enter part of its title in the address bar.
3. Select the suggestion for the saved bookmark.

### Expected Result

- The saved page opens instead of search results for its title.

---

## Pasting a URL with encoded parameters

### Preconditions

- A page is available that displays the values of parameters passed in its URL.
- Example websites: [Test Data](../test_data.md#navigation-and-url).

### Steps

1. Copy a URL with parameters, encoded characters and a fragment.
2. Paste the URL into the address bar and open the page.
3. Check the parameters displayed on the page.

### Expected Result

- The parameter values are passed without loss or modification.

---

## Changing the search engine

### Steps

1. Change the search engine in the browser settings.
2. Search using the address bar.
3. Restart the browser.
4. Perform a different search.
5. Enter the full URL of a website and open it.

### Expected Result

- Both searches use the selected search engine.
- Entering the full URL opens the corresponding website.

---

## Canceling address entry

### Steps

1. Open a website.
2. Edit the URL in the address bar without submitting it.
3. Use the system Back action.

### Expected Result

- The new address does not open.
- The original page remains open.

---

## Page zoom

### Steps

1. Open a page with text and a link that supports zooming.
2. Zoom in by spreading two fingers apart.
3. Zoom out by pinching two fingers together.
4. Follow the link.

### Expected Result

- The zoom level of the current page changes.
- The link opens the correct page after zooming.

---

## Preserving scroll position when going back

### Steps

1. Open a long static page with links and scroll to one of its sections.
2. Follow a link in that section in the same tab.
3. Go back to the previous page.

### Expected Result

- The previous scroll position is restored.

---

## Relaunching after completing the welcome screen

### Steps

1. Complete the welcome screen when launching Vanadium for the first time.
2. Close and reopen the browser.
3. Open a website.

### Expected Result

- The welcome screen is not displayed again.
- The website opens.

---

## Reloading a page after its content changes

Additional check.

### Preconditions

- A page is available whose content can be changed on the server without changing its URL. Caching is disabled.

### Steps

1. Open the page and note its content.
2. Change the page content on the server.
3. Reload the page in the browser.

### Expected Result

- The updated content is displayed.
- The page URL remains unchanged.

---

## Repeating a find-in-page search

### Steps

1. Open a page where the same word occurs several times.
2. Find the word using `Find in page`.
3. Change the query to a word that does not appear on the page.
4. Enter the original word again and navigate between matches.

### Expected Result

- Matches appear again when the original word is re-entered.
- Navigation between matches works.

---

## Searching with a multiword query

### Steps

1. Enter a multiword search query in the address bar.
2. Search without selecting a suggestion.
3. Check the query on the results page.
4. Change the last word and search again.

### Expected Result

- The search engine receives the full query.
- The repeated search uses the modified query.

---

## Copying a long URL in a narrow window

### Steps

1. Open a website using an address that does not fit in the visible area of the address bar.
2. Tap the address bar and scroll to the end of the address.
3. Copy the full URL and compare it with the original.

### Expected Result

- The full URL is copied without losing characters.

---

## Submitting an empty query

### Steps

1. Open a website.
2. Clear the address bar.
3. Try to search without entering any text.
4. Exit address bar editing.

### Expected Result

- No new page opens.
- The original tab remains accessible.

---

## Changing a URL parameter

### Preconditions

- A page is available that displays the values of parameters passed in its URL.
- Example websites: [Test Data](../test_data.md#navigation-and-url).

### Steps

1. Open a URL with a parameter and a fragment.
2. Change only the parameter value in the address bar.
3. Open the modified address.

### Expected Result

- The page receives the new parameter value.
- The URL path and fragment remain unchanged.

---

## Searching without selecting a suggestion

### Steps

1. Open a website.
2. Enter a similar search query containing a space in the address bar so that the previously opened website appears as a suggestion.
3. Search without selecting the suggestion.

### Expected Result

- Search results for the entered query are displayed instead of the previously opened website.

---

## Enabling and disabling Reading mode

### Steps

1. Open a page for which `Show Reading mode` is available.
2. Select `Show Reading mode`.
3. Check the page title and text.
4. Select `Hide Reading mode`.

### Expected Result

- Reading mode displays the content of the open page.
- Disabling Reading mode restores the regular page view.

---

## Preserving Desktop site when switching tabs

### Steps

1. Open a website with different mobile and desktop versions in the first tab and another website in the second tab.
2. Enable `Desktop site` in the first tab.
3. Switch to the second tab.
4. Return to the first tab and open the menu.

### Expected Result

- The first tab continues to display the desktop version of the website.
- The `Desktop site` setting remains enabled.
- The content of the tabs does not change when switching between them.

---

## Finding text after switching tabs

### Steps

1. Open two pages with different text in separate tabs.
2. Use `Find in page` to find a phrase on the first page that does not appear on the second.
3. Switch to the second tab and search for the same phrase.
4. Change the query to a phrase that appears on the second page.

### Expected Result

- The phrase from the first page is not found on the second.
- The phrase from the second page is found and highlighted.

---

## Canceling opening a link in another app

### Preconditions

- A link is available that prompts Android to display an app chooser when opened.

### Steps

1. Open the link.
2. Dismiss the app chooser without selecting an app.
3. Follow a regular HTTPS link on the original page.

### Expected Result

- The original page remains open after cancellation.
- The HTTPS link opens successfully.

---

## Previewing a link

### Steps

1. Touch and hold a link to another page.
2. Select `Preview page`.
3. Check the preview content.
4. Close the preview.

### Expected Result

- The preview displays the page linked to.
- Closing the preview displays the original page.
- No additional tab is created.

---

## Copying a link from the context menu

### Steps

1. Touch and hold a link to another page.
2. Select `Copy link address`.
3. Paste the copied address into a text field.

### Expected Result

- The address of the selected link is copied, not the original page address or the visible link text.

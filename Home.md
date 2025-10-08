Welcome to the FrontRow-Capstone wiki!

## Settings:
This page currently allows users to change UI preferences such as a theme, font size, and sign out. 

File: `../frontend/app/(tabs)/search.tsx`

### Dependencies: 
> * @/components/ThemedText, @/components/ThemedView, @/components/ThemedColor: Custom themed components.
> * Dropdown from react-native-input-select: For text size dropdown
> * @/auth/AuthProvider: For sign out

const { isDarkMode, setIsDarkMode, colors } = useThemedColor();
> * Used to toggle between dark and light modes

const { fontSize, setFontSize } = useFontSize();
> * Used to change font size
> * Font size can be toggled between small, medium, and large 
> > * Refer to textSizeOptions 

### UI:
> * Text size and theme colors are pulled from ThemedColor.tsx, ThemedColor.tsx, and ThemedView.tsx
> * Must use the ThemedView, ThemedText tags to pull from files.


## Search:
File: `../frontend/app/(tabs)/search.tsx`

Dependencies: 
>* `../db/customFoods.ts`
>* `../frontend/app/create-custom-entry.tsx`
>* `../frontend/app/custom-entries-list.tsx`
>* `@/db/firebaseConfig";`

### _Sprint 4 Changes_ 


### Search Algorithm Enhancements

We significantly expanded the product search logic to work entirely within the **Firebase Spark plan limits**. The main changes included:  

1. **Advanced String Matching Without Server Upgrades**  
   - Integrated multiple **string similarity algorithms** (via dynamic programming `dp` and tokenization) directly into the frontend.  
   - Added **Damerau–Levenshtein** distance, **Jaro–Winkler** similarity, and a **token-level Monge–Elkan** approach.  
   - These algorithms enable approximate matches (e.g., partial brand names, typos, substring matches) without requiring Firestore full-text search or paid extensions.  

2. **Static & Dynamic Tag Filtering**  
   - Introduced **static tags** (e.g., *Peanut*, *Soy*) as toggleable filters for quick allergen-based searches.  
   - Built a **dynamic filter sub-menu** allowing users to enter custom tags, applied across both *ingredients* and *warning* fields.  
   - This makes searching by allergens or specific ingredients fast and flexible.  

3. **Drafted UI for Product Details**  
   - Search results now use a **structured card layout** with placeholders for product images, brand name, and additional details.  
   - Expanded product panels display warnings, ingredients, and other metadata for improved clarity.  

4. **Added option to search via barcode**
    - Works for both UPC-A, and UPC-E formats, in the event the product has changed barcodes, which is indicative of ingredient changes. 

Together, these updates make the search both **smarter** and **more user-friendly**, while keeping everything fully client-side and compatible with the Spark plan.


### _Sprint 3 Changes_
As of SPRINT 3 (07/30/25-08/12/25) the Search page, search.tsx, no longer relies on on the fatsecret API to retrieve food data. Unfortunately, fatsecret is not able to reliably provide product information that would be crucial for all users' health concerns beyond that of common allergens.

In response, we're left to create a database ourselves that will contain products with their full food data information listed. 
Rather than querying a third-party database, we (Mars) have created a database of food product items ourselves in the form of a google sheet at https://docs.google.com/spreadsheets/d/1tenydwnCIAhRNvfWM_FE7ZEpmtIzBVaU-nY02tT7b14/edit?usp=sharing. This google sheet contains columns for each products commercial name, their brand owners, their EAN-13 barcode, and most importantly, strings of their ingredients and allergen information/intolerances/dietary restrictions. 

Additionally, we (kyle & mars) have created a database on firebase that is a direct copy of the contents of the google sheet.

Going forward, we'll be demo-ing our app NibbleWise with definisble data to include common products found in US stores that could affect many users' specific needs. 

Despite changes, the search.tsx works relatively the same to previous versions: 

### search.tsx 
The AutocompleteScreen() function loads the search page of our application with a textbar, a button to create custom entries, and a button to view custom entries.

For the textbar, the user inputs a string longer than two characters. Upon typing more than two characters, a debounce function is called to limit the number of calls sent to both Firebase and the Custom database found at `@/db/customFoods.ts`

See here: 
`
  const fetchSuggestions = async (text) => {
    if (text.length < 2) return;
    try {
      await ensureAnonAuth(); 

      const searchText = text.toLowerCase();
      const firestoreQuery = query(
        collection(db, "Products"),     
        where("name_lower", ">=", searchText),
        where("name_lower", "<=", searchText + "\uf8ff")
      );

      const firestoreSnapshot = await getDocs(firestoreQuery);
      const firestoreResults = firestoreSnapshot.docs.map(doc => {
        const d = doc.data();
        return {
          name: d.food_name,     
          barcode: d.barcode,
          brand_name: d.brand_name,
          warning: d.warning,    
          source: 'firebase',
        };
      });

      const customResults = await searchCustomEntries(text);
      console.log(customResults);

      // SPRINT 3: Updated custom entry mapping to match firestore's fields
      const customFormatted = customResults.map(entry => ({
        name: entry.food_name,
        barcode: entry.barcode,              
        brand_name: entry.brand_name ?? '',  
        warning: entry.allergens ?? '',      
        source: 'custom' as const,
      }));

      setCombinedSuggestions([...customFormatted, ...firestoreResults]);
    } catch (err) {
      console.error('Firestore fetch error:', err);
    }
  };

### customFoods.ts
In addition to the Firebase database, NibbleWise supports adding custom entries to the app's own database. Using `SQLite` we've created this database in `../db/customFoods.ts`, a TypeScript file that defines the table with the following columns:
>* ID
>* food_name
>* barcode
>* allergens
>* timestamp 

The database is imported from the `customFoods.ts` file and is then called in `frontend/app/(tabs)/search.tsx` for local instanciation and reference. 

Notable functions that will be called as needed are: `deleteCustomEntry` which upon supplying the id number of entry, deletes it from the databasem and finally `searchCustomEntries` which when given a string as a parameter, queries the database for matching strings. If given nothing, it returns the entire database.

### create-custom-entry.tsx & custom-entries-list.tsx
Both of these files are standard React Native files that contain functions that buttons in `../frontend/app/(tabs)/search.tsx` call for the purpose of displaying, storing, editing, and deleting entries within the database defined in `customFoods.ts`

NOTE: In `create-custom-entry.tsx` we are currently relying on a short key-value dictionary to display optional allergens, dietary restrictions, and intolerances. This should be expanded in later sprints to provide further options and possibly user-submitted entries.

In `custom-entries-list.tsx`, this file contains buttons that call table operations in `customFoods.ts`.

AS OF SPRINT 3 (7/30/25 - 08/12/25) `create-custom-entry.tsx` contains logic in the form of helper functions at the top of the file to store a custom product's barcode as in EAN-13 format _**regardless of its type **_(EAN-13, UPC-A, UPC-E). 

### EAN-13, AKA GTIN-13:
 Previously used in our fatsecret API calls, this is the 13-digit international standard of products' barcodes. Its format is the following 
`[3 digit prefix for product type] [variable digit company prefix] [item reference prefix] [1 check digit]` 

### UPC-A, AKA GTIN-12:
A new 12-digit barcode type for NibbleWise custom entries, the UPC-A barcode is the standard between American and Canadian products. Its format is the following: 
`[ 1 digit prefix for product type/category][5 digit manufacturer number][5 digit product number][1 check digit] `

### UPC-E: 
A new 8-or-6-digit barcode type for NibbleWise custom entries. Its format is the following: 
`[0 or 1, referred to as the Number System (NS)][ 6 data digts][1 check digit]`


## Scan:

The Scan tab utilizes the React Native component built with Expo Camera, which enables barcode scanning for food products. It fetches product data based on the barcode, detects allergens, compares them against a user’s allergen profile, and stores the result in local history. A modal displays the food name, brand, and allergens.

### Dependencies
> * expo-camera: Accesses and controls the device camera.
> * expo-blur: Adds blur effects to modals.
> * react-native: Core UI components.
> * @/components/ThemedText, @/components/ThemedView: Custom themed components.
> * @/db/history: Utility for saving scanned items to local history.

### Functions
> convertUPCEtoUPCA(upce: string): string
> * Converts an 8-digit UPC-E barcode into its equivalent 12-digit UPC-A format.

> calculateCheckDigit(upc: string): string
> * Computes the check digit for an 11-digit UPC-A string using standard UPC-A calculation.

> toGTIN13(barcode: string): string
> * Pads a given barcode to a 13-digit GTIN-13 format by prefixing zeros.

> fetchFoodDetailsByBarcode(barcode: string): Promise<void>
> * Calls the backend API to retrieve food_id using the scanned barcode.
> * Uses the food_id to retrieve detailed product information.
> * Extracts allergen data and compares it against a hardcoded user profile (Milk, Egg, Peanuts).
> * Saves the result to local history using saveToHistory.

### State Variables
> * facing: Sets camera direction (default: 'back').
> * permission: Camera permission status.
> * scanned: Boolean flag to prevent duplicate scans.
> * scannedData: The GTIN-13-formatted barcode string.
> * foodDetails: Object containing product information.
> * loadingDetails: Indicates whether the data is loading.
> * modalVisible: Controls visibility of the food details modal.

### Barcode Scanning Logic
> handleBarcodeScanned
> * Triggered when a supported barcode is detected.
> * Converts UPC-E to UPC-A if necessary.
> * Converts to GTIN-13 format.
> * Fetches food details and sets relevant state variables.
> * Displays results in a modal.

### Permissions
> * Uses useCameraPermissions from expo-camera.
> * If permission is not granted, the UI prompts the user to grant access.

### Modal Behavior
> When modalVisible is true, a modal appears with:
> * Product name and brand.
> * List of allergens.
> * Highlighted allergens that match the user profile.
> * Button to reset and scan another product.

### Supported Barcode Types
> The CameraView is configured to detect:
> * upc_a
> * upc_e
> * ean13
> * ean8

### History Integration
> The saveToHistory function logs:
> * Product name
> * Full list of allergens
> * Allergens that match the user profile

### Results Integration
Results **temporarily **saves scans in a new table to show the user recent scans. Functions similarly to history but is cleared every time the user leaves the page.
> The saveToResults function logs:
> * Product name
> * Full list of allergens
> * Allergens that match the user profile

### Reset Flow
> resetScanner() resets all states and re-enables scanning.
> scanAnother() resets all states except for setSelectedProfile and re-enables scanning. This prevents the choose profile modal from showing up in between every scan until after the user exits the results page.

### Error Handling
> * Errors during API calls are logged to the console.
> * If no data is found, the modal displays fallback messages (e.g. "No food data found").

### View Details Logic
> * fetchProductDetails() - Pulls the details of a selected product from the Products collection. If not located there, it will check the PetProducts collection instead. If a product is found, then the details will be set with setSelectedFoodDetails.
> * When the "View Details" button is pressed (located in renderEntry()) modal will pop up.
> * Modal calls selectedFoodDetails to pull the (image), product title, brand name, barcode, ingredients, and warnings. These are then displayed to the user.

### UI Overview
> * CameraView: Fills the screen to scan barcodes.
> * Scan Box Overlay: White bordered rectangle guiding user placement of barcode.
> * Scanned Modal: Shows product name, brand, allergen tags, done, and scan-again option. The Done button will route to the results page. 
> * Profile Picker Modal: Shows all profiles (person or pet) and groups that have been created by the user so the user can choose who to scan for.
> * Themed Components: Used for styling consistency with the app’s visual system.

## History:

### History Database(@/db/history)
This manages persistent storage for scanned food history using Firebase. It includes functions to initialize the database, insert records, retrieve, delete, and clear scan history.

### Dependencies
> * firebase/firestore: Firestore client
> * @/db/firebaseConfig: db init

### Table schema:
> id: string (document ID, generated by Firestore)
> foodName: string – Name of the scanned food
> warnings: string – Known allergens, if any
> matched: string – Indicates allergen match results (non-empty if harmful)
> createdAt: serverTimestamp() – Firestore timestamp for sorting

### Saving Data
> saveToHistory():
> * Inserts a record into the history table.

> saveToResults():
> * Inserts a record into the history table.

> If a duplicate food_name exists, the insert is updated.

### Retrieving Data
> onHistory()
> * Fetches all rows in the history table ordered by most recent (timestamp DESC).

> Returns an array of row objects with:
> * id
> * foodName
> * warnings
> * matched

### Deleting Data
> deleteHistory()
> * Deletes a single history record by its id.

### Clearing All History
> clearResults(): 
> * Deletes all entries from the results table.

***
### History Screen
Displays previously scanned food items by retrieving them from the local database using onHistory(). Items are split into two lists based on whether a match string (indicating allergens) is present.

### Dependencies
> * @react-navigation/native: for useFocusEffect
> * @/db/history: local database access
> * @/components/ThemedView and ThemedText: for consistent theme support

### State Variables
> * harmful: list of entries with a non-empty match
> * notHarmful: list of entries with no match or an empty string

### History Load Logic
> * Calls onHistory() to fetch all entries
> * Uses useFocusEffect with useCallback to trigger onHistory() each time the screen is focused.
> * Filters results into harmfulEntries and safeEntries
> * Updates state with setHarmful() and setNotHarmful() 

### Render Logic
> * Each entry is displayed with:
> * item.foodName
> * item.warnings (or "None")
> * item.matched (or "None")

> * If either list is empty, fallback text is shown (e.g., "No harmful foods found").

### View Details Logic
> * fetchProductDetails() - Pulls the details of a selected product from the Products collection. If not located there, it will check the PetProducts collection instead. If a product is found, then the details will be set with setSelectedFoodDetails.
> * When the "View Details" button is pressed (located in renderEntry()) modal will pop up.
> * Modal calls selectedFoodDetails to pull the (image), product title, brand name, barcode, ingredients, and warnings. These are then displayed to the user.

### Styling
> * ScrollView container with padding and section headers
> * entry boxes with border, white background, and rounded corners
> * Section headers styled with sectionHeader
> * Placeholder/fallback text styled with emptyText

## Profiles:

### Profile Screen
Displays the current profiles that the user has created, including both singular profiles and group profiles, displaying the allergens recorded for the user on individuals and the members for the groups

### Filename: `Profile.tsx`

### State Variables

> * profileName/groupName: Current name for new/editing profile          
> * selectedAllergens: Allergens selected for a profile              
> * savedProfiles: Profiles from storage            
> * groupName: Name for the new group profile                
> * groupMembers: Selected profiles in group                    
> * groupProfiles: Groups and their member names                 
> * modalVisible: Various flags to control modal visibility     
> * moveMenu: Animated transitions for UI feedback

### Individual Profile Management
> * saveProfile() 
  Saves or updates an individual profile in AsyncStorage.

> * loadProfiles() 
  Loads all stored profiles into local state.

> * handleDeleteProfile(name) 
  Removes a profile by its name.

> * handleEditProfile(profile)
  Prepares a profile for editing by setting form fields.

### Group Profile Management

> * handleSaveGroup()  
  Saves a new group and its selected member profiles.

> * loadGroupProfiles() 
  Loads group names and members from AsyncStorage.

> * handleDeleteGroup(name) 
  Deletes a specific group and updates the state.

### Modal Interaction

> * handleTagPress() 
  Triggers animated allergen selection menu.

> * Modals used for 
> * Selecting between Individual or Group profile  
> * Entering profile name  
> * Selecting allergen tags  
> * Creating a group with profile checkboxes 

### Filename: `Profile.ts`

File containing all relevant helper functions to save personal/group/pet profiles and communicate with the firebase database to store and load those profiles on the profile page

### Profile Helper functions

> * saveProfileFS(name: string, allergens: string[], intolerances: string[], dietary: string[])
> * saveGroupProfile(groupName: string, members: string[])
> * savePetProfile(name: string, petType: string, allergens: string[], intolerances: string[], dietary: string[])

These three functions handle the saving and creation of new profiles to the user's account, taking in relevant fields based on the type of profile. The functions are also used when editing the profile after its creation

If the profile is being created and not edited the function will create a document on firebase and link the document to the account, if one already exists then the current user's profiles will be search by the name of the edited profile, then edit that profile and save any changes made

> * deleteProfileFS(name: string)
> * deleteGroupProfile(groupName: string)
> * deletePetProfile(name: string)

These functions work to delete the profiles from the firebase and the user's account, taking the input of the profile's name then searching the account for that name, once found the profile is removed from the database and the app

> * onProfiles(cb: (rows: ProfileDoc[]) => void): Unsubscribe
> * onGroups(cb: (groups: Record<string, string[]>) => void): Unsubscribe
> * onPetProfiles(cb: (rows: PetProfileDoc[]) => void): Unsubscribe

This set of functions works to facilitate subscriptions to the firebase allowing for realtime updates to the app once changes are made rather than needed to refresh the page for changes to take effect 

The functions are run once the page is opened and while it remains open taking snapshots of the firebase to monitor for changes then replicating them on the app when they occur

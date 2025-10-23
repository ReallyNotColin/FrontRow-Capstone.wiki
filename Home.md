Welcome to the FrontRow-Capstone wiki!

## Settings:
This page currently displays a user's email that is attached to the account and also allows users to change UI preferences such as a theme, font size, change password, and sign out. 

File: `../frontend/app/(tabs)/settings.tsx`

### Sprint 5: (09/24/25 - 10/07/25)
- Added "Enable Multi-Factor Authentication (MFA)" button to provide the user an enhanced security experience. 
- Modified AuthProvider.tsx to enable the user to use TOTP apps like Google Authenticator for future sign-ins.

### Dependencies: 
> * @/components/ThemedText, @/components/ThemedView, @/components/ThemedColor: Custom themed components.
> * Dropdown from react-native-input-select: For text size dropdown
> * @/auth/AuthProvider: For sign out
> * firebase/auth: for updating password

const { isDarkMode, setIsDarkMode, colors } = useThemedColor();
> * Used to toggle between dark and light modes

const { fontSize, setFontSize } = useFontSize();
> * Used to change font size
> * Font size can be toggled between small, medium, and large 
> > * Refer to textSizeOptions 

fetchUser:
> * Pulls user information from a document inside the "users" collection in Firebase. 

handlePasswordChange:
> * Reauthenticates the user to allow password change
> * Updates the password using updatePassword from firebase/auth

### UI:
> * Text size and theme colors are pulled from ThemedColor.tsx, ThemedColor.tsx, and ThemedView.tsx
> * Must use the ThemedView, ThemedText tags to pull from files.

***

## Search:
File: `../frontend/app/(tabs)/search.tsx`

Dependencies: 
>* `../db/customFoods.ts`
>* `../frontend/app/create-custom-entry.tsx`
>* `../frontend/app/custom-entries-list.tsx`
>* `@/db/firebaseConfig";`

### Sprint 6: 

Sprint 6 introduces the late feature of Optical Character Recognition (OCR) scanning using the mobile phone's camera OR an image from the mobile phone's gallery. To get this to work, we utilized the Blaze Plan of our Firebase app and received an API key to enable Google's Vision AI. Upon receiving an image in either base64 or uri format, the Google Vision quickly scans the text. In our `create-ticket.tsx` file, we have string manipulations to scan the output for keywords, including dietary information, ingredients, and nutrition facts. To get this feature to work on a mobile device, we must install firebase's emulators, build them, run them on the computer's LAN IP, add an environment variable containing the LAN IP, and then scan the app with a phone that is on the same wi-fi network. 

What's notable about the emualtors is that in root/firebase.json, you'll find that we are running two emulators: functions and firestore. Each run on their own ports, but both route to the computer's LAN IPv4 address, which seemlessly tie in to emulators or physical devices running the Expo Go application. 

Here's a brief look at how the output of a scanned image is separated between associated `fields` and `raw text`: 

`// root/frontend/app/create-ticket.tsx

      //...contained in CreateTicketScreen() 

      // Hydrate fields onto the form
      if (fields.food_name) setFoodName(fields.food_name);
      if (fields.brand_name) setBrandName(fields.brand_name);
      if (fields.barcode) setBarcode(fields.barcode);
      if (fields.serving) setServing(fields.serving);
      if (fields.serving_amount) setServingAmount(fields.serving_amount);
      if (fields.ingredients) setIngredients(fields.ingredients);
      if (fields.warning) setWarning(fields.warning);

      if (fields.calories) setCalories(fields.calories);
      if (fields.fat) setFat(fields.fat);
      if (fields.saturated_fat) setSaturatedFat(fields.saturated_fat);
      if (fields.trans_fat) setTransFat(fields.trans_fat);
      if (fields.monounsaturated_fat) setMonoFat(fields.monounsaturated_fat);
      if (fields.polyunsaturated_fat) setPolyFat(fields.polyunsaturated_fat);
      if (fields.cholesterol) setCholesterol(fields.cholesterol);
      if (fields.sodium) setSodium(fields.sodium);
      if (fields.carbohydrate) setCarb(fields.carbohydrate);
      if (fields.sugar) setSugar(fields.sugar);
      if (fields.added_sugars) setAddedSugars(fields.added_sugars);
      if (fields.fiber) setFiber(fields.fiber);
      if (fields.protein) setProtein(fields.protein);
      if (fields.potassium) setPotassium(fields.potassium);
      if (fields.calcium) setCalcium(fields.calcium);
      if (fields.iron) setIron(fields.iron);
      if (fields.vitamin_d) setVitaminD(fields.vitamin_d);

      // Open debug modal so you can inspect the full payload
      setLastScan({ rawText, fields });
`
Here's a checklist for running the app on a mobile device. Please note that you'll be using multiple terminals: 

0. In the root directory of FrontRow-Capstone, install the firebase tools. This installs the functions and firestore emulators; 
`npm install -g firebase-tools`

1. Change directories so the current directory is in FrontRow-Capstone/backend/functions/
Once in the directory, install of the needed packages/modules/libraries, then build the emulators. A prompt may come up that asks which emulators you'll want to install and the firestore and functions emulators should be selected by default. 
NOTE: later on, if you receive a package/module/library error, it's likely that a required packge isn't installed locally on your machine and you'll have to install that specific package/module/library here in backend/functions. 
 
`npm i`
`npm run build` 

2. Run the emulators in root/
// you might have to run this command with an addiitonal flag: --only functions,firestore if you have more firebase emulators install
`firebase emulators:start --project nibblewise-78537 --config .\firebase.json`

3. Now that the emulators are running, open a new terminal in Frontend-Capstone
To get the app to work on your phone, you'll need to retrieve your computer's LAN IP address, and make sure both the computer AND the mobile device are on the same wi-fi. On a windows device, run the command 'ip-config' and choose the ipv4 address under the Wireless LAN adapter Wi-Fi. 
Finally, run the following commands: add the ipv4 as an environment variable with this specific name, then launch the app using the final command shown below. You can launch the app using the Expo-Go version, not the Dev-Build version unless you need something only on the build version. 
`$env:EXPO_PUBLIC_EMULATOR_HOST="do-ipconfig-in-powershell-to-get-ip4-address-and-paste-it-here"`
`npx expo start `


4. After running the app, you can close the emulators with the following commands.
// Cancel the emulators with Ctrl+C
// After closing, the ports the emulators will likely still be up. Find the Proccess ID (PID) that's still listening on the ports that the emulators ran on and then kill them 

// Example: the firestore emulator runs on port 8080, run this command to find the PID 
// you will see something like this: 
// TCP    0.0.0.0:8080           0.0.0.0:0              LISTENING       31832 <-- This is the PID 
netstat -ano | findstr :8080        

// kill the zombie process 
taskkill /PID 31832 /F 


### Sprint 5 (09/24/25 - 10/07/25)
- Added a "Can't Find Product" button to allow the user to submit tickets containing custom food product information for NibbleWise developers to approve to append to their database. 
- Added the ability to scan, as well as choose photos, to auto-fill the details of the custom food product. 
- WIP: OCR is not performing optimally.

Sprint 5 elevated our project to Firebase's Blaze plan, giving us access to TOTP methods with Goodle Cloud services, as well as OCR capability using Cloud Vision API.

### Sprint 4: (09/08/25 - 09/22/25) 
- Added static/dynamic tags to allow the user to filter NibbleWise's database according to the selected tags.
- Added the ability to search via barcode (GTIN, UPC-A/E).
- Added multiple string comparison algorithms (Damerau-Levenshtein, Jaro-Winkler, Monge-Elkan) to allow semi-successful string search and comparison with the Firebase Spark Plan.
- Added draft of product details upon clicking "View" on a product's card. 

### Sprint 3: (07/30/25 - 08/12/25)
- Removed fatsecret API calls completely. 
- Created API calls to new, independently-owned Firestore database. 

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

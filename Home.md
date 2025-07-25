Welcome to the FrontRow-Capstone wiki!

## Settings:
## Search:

The Search Page of NibbleWise is where most of the RESTful API calls to fatsecretPlatform are made. 

Through `GET` and `POST` requests with OAuth 2.0 security practices, we're able to query fatsecret's functions with parameters to retrieve a product's food data. 

To begin searching for a product, the first function we must query is `food.find_id_for_barcode`, with a 13-digit number that's usually displayed under the barcode of a food product. This will retrieve the `food_id` parameter that we will use for the next function.

`food.get.v4` will take in the `food_id` parameter and look up the product within fatsecret's own database and return a JSON list of the product's name, its brand, and the url link to fatsecret's own website to view the entry. Because fatsecret was generous enough to provide us a "Premier Free" tier of their service, we're able to make this query with additional boolean (true or false) parameters to retrieve ADDITIONAL food data, such as serving size recommendations, allergen information, and pictures that were taken of the product.

NOTE: As users of fatsecret's services, we are unable to directly store all of this information for a period exceeding 24 hours; to prevent scummy behavior such as copying all of fatsecret's database and posing it as our own work. As such, the only data we're allowed to store indefinitely is the `food_id`.

Finally, we can call the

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

### Local History Integration
> The saveToHistory function logs:
> * Product name
> * Full list of allergens
> * Allergens that match the user profile


### Reset Flow
> resetScanner() resets all state and re-enables scanning.

### Error Handling
> * Errors during API calls are logged to the console.
> * If no data is found, the modal displays fallback messages (e.g. "No food data found").

### UI Overview
> * CameraView: Fills the screen to scan barcodes.
> * Scan Box Overlay: White bordered rectangle guiding user placement of barcode.
> * Modal: Shows product name, brand, allergen tags, and scan-again option.
> * Themed Components: Used for styling consistency with the app’s visual system.

## History:

### History Database(@/db/history)
This manages persistent storage for scanned food history using SQLite via the expo-sqlite package. It includes functions to initialize the database, insert records, retrieve, delete, and clear scan history.

### Dependencies
> expo-sqlite: Provides a lightweight SQLite wrapper for local storage on mobile.

### Initialization
> initDB(): Promise<void>
> * Initializes the SQLite database and creates a history table.

### Table schema:
> id: INTEGER PRIMARY KEY AUTOINCREMENT
> food_name: TEXT UNIQUE
> allergens: TEXT
> match: TEXT
> timestamp: INTEGER (milliseconds since epoch)

### Saving Data
> saveToHistory(foodName: string, allergens: string, match: string): Promise<void>
> * Inserts a record into the history table.

> If a duplicate food_name exists, the insert is skipped.

### Retrieving Data
> getHistory(): Promise<Array<any>>
> * Fetches all rows in the history table ordered by most recent (timestamp DESC).

> Returns an array of row objects with:
> * id
> * food_name
> * allergens
> * match
> * timestamp

### Deleting Data
> deleteHistoryItem(id: number): Promise<void>
> * Deletes a single history record by its id.

### Clearing All History
> clearHistory(): Promise<void>
> * Deletes all entries from the history table.

Notes:
* This module assumes that initDB() is called before using any other function.

***
### History Screen
Displays previously scanned food items by retrieving them from the local database using getHistory(). Items are split into two lists based on whether a match string (indicating allergens) is present.

### Dependencies
> * @react-navigation/native: for useFocusEffect
> * @/db/history: local database access
> * @/components/ThemedView and ThemedText: for consistent theme support

### State Variables
> * harmful: list of entries with a non-empty match
> * notHarmful: list of entries with no match or an empty string

### History Load Logic
> * Calls getHistory() to fetch all entries
> * Uses useFocusEffect with useCallback to trigger loadHistory() each time the screen is focused.
> * loadHistory() fetches data from getHistory()
> * Filters results into harmfulEntries and safeEntries
> * Updates state with setHarmful() and setNotHarmful()

### Render Logic
> * Each entry is displayed with:
> * item.food_name
> * item.allergens (or "None")
> * item.match (or "None")

> * If either list is empty, fallback text is shown (e.g., "No harmful foods found").

### Styling
> * ScrollView container with padding and section headers
> * entry boxes with border, white background, and rounded corners
> * Section headers styled with sectionHeader
> * Placeholder/fallback text styled with emptyText

## Profiles:

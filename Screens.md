# Home Screen Documentation

## Overview

The **Home Screen** serves as the entry point for the company app. Its primary role is to check if a user profile is stored locally and redirect unauthenticated users to the **Login Screen**. If the profile exists, it displays a menu card that navigates to the **Menu Screen**.

---

## Code Analysis

### Key Features

1. **Profile Retrieval**:
   - Fetches the user profile from local storage (`StorageService`).
   - Redirects the user to the **Login Screen** if the profile is not found.

2. **Navigation**:
   - Displays a menu card that navigates to the **Menu Screen** when clicked.

3. **UI Elements**:
   - A single `Card` component with a title and an image is displayed if the profile is found.

4. **Asynchronous Data Fetching**:
   - Uses a promise to retrieve the profile asynchronously from `StorageService`.

---

### Strengths

1. **Dynamic Navigation**:
   - Automatically navigates to the **Login Screen** if no profile is found.
   
2. **Simple Design**:
   - Displays a single menu card for navigation to the next screen.

---

### Potential Improvements

1. **Asynchronous Handling**:
   - Directly calling `storageService.get` in the component body can lead to unnecessary re-renders. Wrapping this call in a `useEffect` hook ensures it executes only when the component mounts.

2. **Empty State Handling**:
   - Currently, the screen renders an empty fragment (`<></>`) when no profile is found. A loading indicator or a placeholder would enhance user experience.

3. **Error Handling**:
   - The component does not handle potential errors from `StorageService.get`. Adding error handling for failed profile retrieval would improve robustness.

4. **Profile State Initialization**:
   - The `profile` state is initialized as an empty object (`{}`). Using `null` as the initial value would make conditional rendering cleaner.

---

## Flow of Operations

### 1. Profile Retrieval

- The component calls `StorageService.get` to fetch the profile from local storage:
  - **If a profile is found**:
    - Updates the `profile` state with the retrieved data.
  - **If no profile is found**:
    - Navigates the user to the **Login Screen**.

### 2. UI Rendering

- **Authenticated State**:
  - If the `profile` is successfully retrieved, a menu card is displayed. Clicking the card navigates the user to the **Menu Screen**.
- **Unauthenticated State**:
  - If no profile is found, the user is redirected to the **Login Screen**.

---

## Code Walkthrough

### Profile Retrieval

- **Code**:
  ```typescript
  storageService.get(StoredKey.PROFILE).then((data: any) => {
      if (!data) {
          navigation.navigate('Login');
      }
      setProfile(data);
  });
  ```

# LoginScreen Component Documentation

## Overview

The **LoginScreen** provides the authentication interface for the application. Users input their private key (`nsec`) to authenticate and retrieve their profile using the Nostr protocol. The component manages navigation to other screens based on authentication status.

---

## Code Analysis

### Key Features

1. **Authentication**:
   - Accepts a private key (`nsec`) input from the user.
   - Verifies the key against the Nostr relay node.
   - If successful, stores the profile in `StorageService` and navigates to the **Nostrlivery** screen.

2. **Pre-authentication Checks**:
   - Checks for the presence of the node's public key (`NODE_NPUB`).
     - If missing, navigates to the **NodeSelectionScreen**.
   - Checks for an existing user profile (`PROFILE`).
     - If present, navigates directly to the **Nostrlivery** screen.

3. **Error Feedback**:
   - Displays an error message using `react-native-toast-message` if authentication fails.

4. **UI Components**:
   - A secure text input for entering the private key.
   - A button to trigger the authentication process.

---

### Strengths

1. **Dynamic Navigation**:
   - Automatically redirects users to the appropriate screen based on their authentication status.

2. **Secure Input Handling**:
   - Uses a secure text input field for entering private keys.

3. **Feedback Mechanism**:
   - Notifies users of authentication failures through a toast message.

---

### Potential Improvements

1. **Error Handling**:
   - Add error handling for network failures during authentication.

2. **Input Validation**:
   - Validate the format of the `nsec` key before making a backend request to improve efficiency.

3. **Loading Indicator**:
   - Add a loading spinner to indicate ongoing authentication operations.

---

## Flow of Operations

### 1. Pre-authentication Checks

- The component performs two asynchronous checks during initialization:
  1. Verifies the presence of the node's public key (`NODE_NPUB`) in `StorageService`:
     - If missing, navigates to the **NodeSelectionScreen**.
  2. Checks if a user profile (`PROFILE`) is already present:
     - If present, navigates directly to the **Nostrlivery** screen.

- **Code**:
  ```typescript
  storageService.areValuesPresent(StoredKey.NODE_NPUB).then((isPresent) => {
      if (!isPresent) {
          navigation.navigate("NodeSelectionScreen");
      }
  });

  storageService.areValuesPresent(StoredKey.PROFILE).then((isPresent) => {
      if (isPresent) {
          navigation.navigate("Nostrlivery");
      }
  }).catch(e => { console.log(e) });

### 2. Authentication Process

- **User Input**:
  - The user enters their private key (`nsec`) in a secure text input field.

- **Profile Retrieval**:
  - The `authenticate` function is triggered by the "Enter" button.
  - It performs the following steps:
    1. Stores the inputted `nsec` in `StorageService`.
    2. Decodes the `nsec` to extract the public key using `nip19.decode` and `getPublicKey`.
    3. Sends a query to the node via `NodeService.queryEvent` to fetch the user's profile.
    4. **If a profile is retrieved**:
       - Stores the profile in `StorageService`.
       - Navigates the user to the **Nostrlivery** screen.
    5. **If no profile is retrieved**:
       - Removes the invalid `nsec` from `StorageService`.
       - Displays an error message using `react-native-toast-message`.

- **Code**:
  ```typescript
  const authenticate = async () => {
      await storageService.set(StoredKey.NSEC, nsecInput);

      const profile = await nodeService.queryEvent({
          kinds: [0],
          authors: [getPublicKey(nip19.decode(nsecInput).data as Uint8Array)],
      });

      if (!isEmpty(profile)) {
          await storageService.set(StoredKey.PROFILE, profile);
          navigation.navigate("Nostrlivery");
      } else {
          await storageService.remove(StoredKey.NSEC);
          Toast.show({
              type: "error",
              text1: "Failed to login",
          });
      }
  };

### 3. UI Rendering

The **LoginScreen** renders the following UI elements:

1. **Header Text**:
   - A bold and large header displaying "Login" at the top of the screen.

2. **Label for Input**:
   - A label prompting the user to enter their private key (`nsec`).

3. **TextInput Field**:
   - A secure text input field for entering the private key.
   - The field updates the `nsecInput` state with the user's input.

4. **Action Button**:
   - A purple button labeled "Enter".
   - When pressed, it triggers the `authenticate` function to validate the input and navigate accordingly.

#### **Complete UI Code**:
```typescript
return (
    <View style={styles.container}>
        {/* Header */}
        <Text style={{ fontWeight: "bold", fontSize: 20, marginBottom: "2%" }}>
            Login
        </Text>
        
        {/* Input Label */}
        <Text style={styles.label}>Enter your nsec</Text>
        
        {/* Text Input */}
        <TextInput
            style={styles.input}
            onChangeText={onChangeNsecInput}
            secureTextEntry={true}
        />
        
        {/* Submit Button */}
        <ActionButton
            title={"Enter"}
            color={"purple"}
            onPress={authenticate}
        />
    </View>
);
```

### 4. Styling

The `LoginScreen` component uses minimal styling to provide a clean and simple layout for the user interface. Below is the breakdown of the styles applied:

#### **Styling Definitions**
```typescript
const styles = StyleSheet.create({
    container: {
        marginBottom: 16,        // Adds spacing at the bottom of the container
        margin: "2%",           // Adds consistent margins on all sides
        marginTop: "25%",       // Centers the content vertically
    },
    label: {
        marginBottom: 8,        // Adds spacing below the label
        fontWeight: "bold",     // Makes the label text bold
    },
    input: {
        borderWidth: 1,         // Adds a 1-pixel border
        borderColor: "#ccc",    // Sets the border color to a light gray
        borderRadius: 5,        // Rounds the corners of the input field
        padding: 10,            // Adds internal spacing inside the input
        fontSize: 16,           // Sets the font size for the text input
        marginBottom: "2%",     // Adds spacing below the input field
    },
});
```
# MenuScreen Component Documentation

## Overview

The **MenuScreen** component provides an interface for managing menu items. It allows users to view, add, edit, and remove menu items while syncing changes with the backend using Nostr events. Menu items are displayed in categories for better organization.

---

## Key Features

1. **Menu Management**:
   - View menu items grouped by categories.
   - Add new menu items.
   - Edit existing menu items.
   - Remove menu items with a confirmation dialog.

2. **Backend Integration**:
   - Syncs menu updates with the backend using signed Nostr events.
   - Retrieves menu data from the backend on component mount.

3. **Local Data Storage**:
   - Saves and retrieves menu data from `StorageService`.

4. **Dynamic Rendering**:
   - Dynamically updates the menu list on changes such as additions, edits, or deletions.

---

## Code Analysis

### Strengths

1. **Category Grouping**:
   - Uses the `groupBy` utility to organize menu items by their categories for easier navigation.

2. **Navigation Integration**:
   - Redirects to the "Menu Item" screen for adding or editing items.

3. **Data Synchronization**:
   - Ensures that menu updates are synced with both local storage and the backend.

4. **User Feedback**:
   - Displays a confirmation dialog before removing a menu item.

---

### Potential Improvements

1. **Index Management**:
   - The current approach of assigning indices to menu items dynamically in the `useEffect` hook is fragile. A more robust unique identifier (e.g., UUID) should be used.

2. **Error Handling**:
   - Missing error handling for asynchronous operations such as data fetching and syncing.

3. **UI Enhancements**:
   - Add a loading spinner during data fetching.
   - Display a placeholder or message when the menu is empty.

4. **Code Organization**:
   - Extract repetitive logic, such as assigning indices and updating menus, into reusable functions.

---

## Flow of Operations

### 1. Component Initialization

- **Retrieve Menu Data**:
  - On component mount, fetches the menu data from the backend using the user's private key (`nsec`) and stores it in local storage.
  - **Code**:
    ```typescript
    useEffect(() => {
        const nsec = storageService.get(StoredKey.NSEC).then(nsec => {
            nodeService.queryEvent({
                kinds: [30000],
                authors: [getPublicKey(nip19.decode(nsec).data as Uint8Array)]
            }).then(menu => {
                menu.forEach((i: any, index: number) => i.index = index); // Temporary index assignment
                setMenu(menu);
                storageService.set(StoredKey.MENU, menu);
            });
        });
    }, []);
    ```

- **Handle Navigation Back**:
  - Reloads menu data from local storage when navigating back to this screen.
  - **Code**:
    ```typescript
    useEffect(() => {
        if (isNavigation) {
            storageService.get(StoredKey.MENU).then((menu) => {
                menu.forEach((i: any, index: number) => i.index = index);
                setMenu(menu);
            });
        }
    });
    ```

---

### 2. Menu Item Removal

- **Confirmation Dialog**:
  - Displays a confirmation dialog before removing an item.
  - **Code**:
    ```typescript
    const removeAlert = async (name: string, index: number) => {
        Alert.alert('Remove Item', 'Are you sure you want to remove the item ' + name + '?', [
            { text: 'Cancel', style: 'cancel' },
            { text: 'OK', onPress: () => remove(index) },
        ]);
    };
    ```

- **Remove Item**:
  - Removes the item from the menu, updates the backend, and refreshes the local data.
  - **Code**:
    ```typescript
    const remove = async (index: number) => {
        if (index > -1) {
            menu.splice(index, 1);
        }
        const nsec = await storageService.get(StoredKey.NSEC);
        const menuUpdateEvent = nostrService.signNostrEvent(nsec, 30000, [["n", "menu"]], menu);
        const event = nostrService.signNostrliveryEvent(nsec, "PUBLISH_EVENT", { event: menuUpdateEvent });
        await nodeService.postEvent(event);
        await storageService.set(StoredKey.MENU, menu);
        setMenu(menu);
        forceUpdate();
    };
    ```

---

### 3. Menu Item Editing

- Navigates to the "Menu Item" screen with the selected item's index.
- **Code**:
  ```typescript
  const edit = async (index: number) => {
      navigation.navigate("Menu Item", { index });
  };
```

### 4. Adding a New Item

The `MenuScreen` component allows users to navigate to the **Menu Item Screen** to add a new menu item.

- **Functionality**:
  - Displays an **ActionButton** at the bottom of the screen.
  - Clicking the button triggers navigation to the "Menu Item" screen for adding a new item.

- **Code**:
  ```typescript
  <ActionButton
      title={"Add Item"}                  // Button label
      color={"purple"}                    // Button color
      onPress={() => navigation.navigate("Menu Item")} // Navigation to "Menu Item" screen
  />
```

### 5. UI Rendering

The `MenuScreen` dynamically renders menu items grouped by their categories. It uses `List.Section` and `List.Item` components for structured and visually appealing layouts. Below is a detailed explanation of the UI rendering process:

---

#### **Grouped Menu Display**
- **Grouping Logic**:
  - The `groupBy` utility is used to organize menu items by their categories.
  - Example:
    ```typescript
    const categories = groupBy(menu, "Categories");
    ```

- **Iterating Over Categories**:
  - Each category is rendered as a section with a subheader. The menu items within the category are displayed as a list.
  - Example:
    ```typescript
    {Object.keys(categories).map((category: string) =>
        <>
            <List.Subheader>{category}</List.Subheader>
            {categories[category].map((i: any) =>
                <List.Item
                    key={i.index}
                    title={i["Name"] + " - " + i["Price"]}
                    description={i["Description"]}
                    left={() => <Image style={{ width: 60, height: 60 }} source={{ uri: i["Image URL"] }} />}
                    right={() =>
                        <>
                            <TouchableOpacity style={{ marginRight: '2%' }} onPress={() => edit(i.index)}>
                                <List.Icon icon="pencil" />
                            </TouchableOpacity>
                            <TouchableOpacity onPress={() => removeAlert(i["Name"], i.index)}>
                                <List.Icon icon="delete" />
                            </TouchableOpacity>
                        </>
                    }
                />
            )}
        </>
    )}
    ```

---

#### **Components Breakdown**

1. **List.Section**:
   - Groups all categories and menu items.
   - Example:
     ```typescript
     <List.Section>
         {/* Category and items rendering */}
     </List.Section>
     ```

2. **List.Subheader**:
   - Displays the category name as a subheader for each group of menu items.
   - Example:
     ```typescript
     <List.Subheader>{category}</List.Subheader>
     ```

3. **List.Item**:
   - Displays individual menu items with the following details:
     - **Title**: Combines the item's name and price.
     - **Description**: A brief description of the menu item.
     - **Left Icon**: An image of the menu item.
     - **Right Actions**: Edit and delete buttons.
   - Example:
     ```typescript
     <List.Item
         key={i.index}
         title={i["Name"] + " - " + i["Price"]}
         description={i["Description"]}
         left={() => <Image style={{ width: 60, height: 60 }} source={{ uri: i["Image URL"] }} />}
         right={() =>
             <>
                 <TouchableOpacity style={{ marginRight: '2%' }} onPress={() => edit(i.index)}>
                     <List.Icon icon="pencil" />
                 </TouchableOpacity>
                 <TouchableOpacity onPress={() => removeAlert(i["Name"], i.index)}>
                     <List.Icon icon="delete" />
                 </TouchableOpacity>
             </>
         }
     />
     ```

4. **ActionButton**:
   - Provides a button to add a new menu item.
   - Example:
     ```typescript
     <ActionButton
         title={"Add Item"}
         color={"purple"}
         onPress={() => navigation.navigate("Menu Item")}
     />
     ```

---

#### **Styling**
- **Layout**:
  - The component uses a simple layout with consistent margins to ensure a clean display.
  - Example:
    ```typescript
    <View style={{ margin: '2%' }}>
        {/* Menu rendering */}
    </View>
    ```

- **Image**:
  - The item's image is styled with fixed dimensions for uniformity:
    ```typescript
    <Image style={{ width: 60, height: 60 }} source={{ uri: i["Image URL"] }} />
    ```

- **Right Actions**:
  - The edit and delete buttons are styled with spacing to ensure they don't overlap:
    ```typescript
    <TouchableOpacity style={{ marginRight: '2%' }} onPress={() => edit(i.index)}>
        <List.Icon icon="pencil" />
    </TouchableOpacity>
    ```

---

#### **Complete UI Example**
Here’s the complete rendering logic for the `MenuScreen`:

```typescript
return (
    <View style={{ margin: '2%' }}>
        {menu && <List.Section>
            {Object.keys(categories).map((category: string) =>
                <>
                    <List.Subheader>{category}</List.Subheader>
                    {categories[category].map((i: any) =>
                        <List.Item
                            key={i.index}
                            title={i["Name"] + " - " + i["Price"]}
                            description={i["Description"]}
                            left={() => <Image style={{ width: 60, height: 60 }} source={{ uri: i["Image URL"] }} />}
                            right={() =>
                                <>
                                    <TouchableOpacity style={{ marginRight: '2%' }} onPress={() => edit(i.index
```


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

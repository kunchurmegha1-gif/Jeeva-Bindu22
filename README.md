# Jeeva-Bindu Android App Development - Complete SOP Document

I'll create a comprehensive SOP (Standard Operating Procedure) document for your blood donor directory app development. This will include screen-by-screen prompts, navigation flow, and complete technical specifications.

---

# JEEVA-BINDU BLOOD DONOR DIRECTORY
## Standard Operating Procedure (SOP) for Development

**Project ID:** 100  
**Version:** 1.0  
**Date:** 2024  
**Technology Stack:** Android (Kotlin), Firebase, FCM, Google Maps API

---

## TABLE OF CONTENTS

1. [Executive Summary](#executive-summary)
2. [Application Architecture](#application-architecture)
3. [Screen-by-Screen Specifications](#screen-specifications)
4. [Backend Implementation](#backend-implementation)
5. [API & Integration Details](#api-integration)
6. [Database Schema](#database-schema)
7. [Navigation Flow](#navigation-flow)
8. [Security Implementation](#security)
9. [Testing Requirements](#testing)
10. [Deployment Guide](#deployment)

---

## 1. EXECUTIVE SUMMARY

### 1.1 Project Overview
Jeeva-Bindu is a location-first, rapid-response blood donor directory Android application designed to solve critical blood shortage emergencies in intra-state hospitals, especially for rare blood groups like O-negative.

### 1.2 Core Objectives
- Enable emergency blood request posting by hospitals
- Match available donors within proximity (location-based)
- Send push notifications within 30 seconds
- Track donor eligibility (90-day rule)
- Facilitate direct communication between donors and hospitals

### 1.3 Technology Stack

| Component | Technology |
|-----------|-----------|
| Frontend | Android (Kotlin/Java) |
| Backend | Firebase Cloud Functions |
| Database | Firebase Firestore |
| Authentication | Firebase Auth (Phone OTP + Email/Password) |
| Messaging | Firebase Cloud Messaging (FCM) |
| Maps | Google Maps API |
| Storage | Firebase Cloud Storage |

---

## 2. APPLICATION ARCHITECTURE

### 2.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────┐
│              ANDROID APPLICATION (Kotlin)            │
├─────────────────────────────────────────────────────┤
│  UI Layer (Activities/Fragments)                    │
│  ├─ Authentication Screens                          │
│  ├─ Donor Screens                                   │
│  ├─ Hospital Screens                                │
│  └─ Admin Screens                                   │
├─────────────────────────────────────────────────────┤
│  Business Logic Layer (ViewModels)                  │
│  ├─ Authentication ViewModel                        │
│  ├─ Donor ViewModel                                 │
│  ├─ Hospital ViewModel                              │
│  └─ Notification ViewModel                          │
├─────────────────────────────────────────────────────┤
│  Data Layer (Repositories)                          │
│  ├─ User Repository                                 │
│  ├─ Donation Repository                             │
│  └─ Location Repository                             │
└─────────────────────────────────────────────────────┘
                          ↓↑
┌─────────────────────────────────────────────────────┐
│              FIREBASE BACKEND SERVICES               │
├─────────────────────────────────────────────────────┤
│  Firebase Authentication (Phone + Email)            │
│  Firebase Firestore (Real-time Database)            │
│  Firebase Cloud Functions (Business Logic)          │
│  Firebase Cloud Messaging (Push Notifications)      │
│  Firebase Cloud Storage (Profile Images)            │
│  Google Maps API (Location Services)                │
└─────────────────────────────────────────────────────┘
```

### 2.2 User Roles & Permissions

| Role | Capabilities |
|------|-------------|
| **Donor** | Register, update profile, receive alerts, accept/decline requests, view donation history |
| **Hospital Staff** | Post emergency requests, view available donors, confirm donations, rate donors |
| **Admin** | Manage users, verify hospitals, view analytics, system monitoring |

---

## 3. SCREEN-BY-SCREEN SPECIFICATIONS

### SCREEN 1: SPLASH SCREEN
**File Name:** `SplashActivity.kt`

**Purpose:** App branding and initialization

**UI Elements:**
- App logo (Jeeva-Bindu)
- Tagline: "Save Lives, Donate Blood"
- Loading animation
- Version number (bottom)

**Backend Logic:**
```kotlin
// Check if user is already logged in
if (Firebase.auth.currentUser != null) {
    // Check user role from Firestore
    // Navigate to appropriate dashboard
} else {
    // Navigate to Welcome Screen
}
```

**Duration:** 2-3 seconds

**Navigation:**
- If logged in → Role-based Dashboard
- If not logged in → Welcome Screen

---

### SCREEN 2: WELCOME SCREEN
**File Name:** `WelcomeActivity.kt`

**Purpose:** Introduction to app features

**UI Elements:**
- ViewPager with 3 slides:
  - Slide 1: "Find Blood Donors Instantly" (illustration)
  - Slide 2: "Location-Based Matching" (map illustration)
  - Slide 3: "Save Lives in Golden Hour" (emergency illustration)
- Skip button (top-right)
- Next/Get Started button (bottom)
- Page indicators (dots)

**Navigation:**
- Skip/Get Started → Login Selection Screen

---

### SCREEN 3: LOGIN SELECTION SCREEN
**File Name:** `LoginSelectionActivity.kt`

**Purpose:** Choose authentication method and user role

**UI Elements:**

**Header Section:**
- App logo
- Title: "Welcome to Jeeva-Bindu"

**Login Method Selection:**
- Button: "Continue with Phone Number" (Primary - Red)
- Button: "Continue with Email" (Secondary - White with border)
- Divider text: "OR"

**Role Selection (Radio Buttons):**
- ○ I am a Donor
- ○ I am Hospital Staff
- ○ I am an Administrator

**Footer:**
- Text: "Don't have an account? Sign Up"
- Terms & Privacy Policy links

**Navigation:**
- Phone Login → Phone Authentication Screen
- Email Login → Email Authentication Screen
- Sign Up → Registration Selection Screen

---

### SCREEN 4A: PHONE AUTHENTICATION SCREEN
**File Name:** `PhoneAuthActivity.kt`

**Purpose:** Login/Register with phone number and OTP

**UI Components:**

**Step 1 - Phone Number Entry:**
```xml
<Layout>
  <Title>Enter Your Phone Number</Title>
  <CountryCodePicker>+91</CountryCodePicker>
  <EditText>Phone Number (10 digits)</EditText>
  <Button>Send OTP</Button>
  <TextView>Back to login options</TextView>
</Layout>
```

**Step 2 - OTP Verification:**
```xml
<Layout>
  <Title>Enter OTP</Title>
  <Subtitle>Code sent to +91-XXXXX-XXXXX</Subtitle>
  <OTPInputFields>
    <EditText maxLength="1" />
    <EditText maxLength="1" />
    <EditText maxLength="1" />
    <EditText maxLength="1" />
    <EditText maxLength="1" />
    <EditText maxLength="1" />
  </OTPInputFields>
  <TextView>Didn't receive? <Resend OTP></TextView>
  <Button>Verify & Continue</Button>
</Layout>
```

**Backend Implementation:**
```kotlin
// Firebase Phone Authentication
fun sendOTP(phoneNumber: String) {
    val options = PhoneAuthOptions.newBuilder(auth)
        .setPhoneNumber(phoneNumber)
        .setTimeout(60L, TimeUnit.SECONDS)
        .setActivity(this)
        .setCallbacks(callbacks)
        .build()
    PhoneAuthProvider.verifyPhoneNumber(options)
}

fun verifyOTP(code: String) {
    val credential = PhoneAuthProvider.getCredential(verificationId, code)
    signInWithPhoneAuthCredential(credential)
}

fun signInWithPhoneAuthCredential(credential: PhoneAuthCredential) {
    auth.signInWithCredential(credential)
        .addOnCompleteListener { task ->
            if (task.isSuccessful) {
                checkUserExists()
            }
        }
}

fun checkUserExists() {
    val userId = auth.currentUser?.uid
    firestore.collection("users").document(userId)
        .get()
        .addOnSuccessListener { document ->
            if (document.exists()) {
                // User exists, navigate to dashboard
                navigateToRoleBasedDashboard()
            } else {
                // New user, navigate to profile creation
                navigateToProfileCreation()
            }
        }
}
```

**Validation:**
- Phone number must be exactly 10 digits
- OTP must be 6 digits
- Auto-read OTP using SMS Retriever API
- Resend OTP after 60 seconds

**Navigation:**
- Existing user → Role-based Dashboard
- New user → Profile Creation Screen

---

### SCREEN 4B: EMAIL AUTHENTICATION SCREEN
**File Name:** `EmailAuthActivity.kt`

**Purpose:** Login/Register with email and password

**UI Components:**

**Login Mode:**
```xml
<Layout>
  <Title>Login with Email</Title>
  <EditText hint="Email Address" inputType="textEmailAddress"/>
  <EditText hint="Password" inputType="textPassword"/>
  <CheckBox>Remember Me</CheckBox>
  <Button>Login</Button>
  <TextView>Forgot Password?</TextView>
  <Divider>OR</Divider>
  <TextView>Don't have account? <Sign Up></TextView>
</Layout>
```

**Sign Up Mode:**
```xml
<Layout>
  <Title>Create Account</Title>
  <EditText hint="Full Name"/>
  <EditText hint="Email Address" inputType="textEmailAddress"/>
  <EditText hint="Password" inputType="textPassword"/>
  <EditText hint="Confirm Password" inputType="textPassword"/>
  <EditText hint="Phone Number" inputType="phone"/>
  
  <TextView>Phone Verification Required</TextView>
  <Button>Send OTP to Phone</Button>
  <EditText hint="Enter OTP" visibility="gone" id="otpField"/>
  
  <CheckBox>I agree to Terms & Conditions</CheckBox>
  <Button>Create Account</Button>
  <TextView>Already have account? <Login></TextView>
</Layout>
```

**Backend Implementation:**
```kotlin
// Email/Password Registration with Phone OTP
fun registerWithEmail(email: String, password: String, phone: String) {
    // Step 1: Verify phone number first
    sendPhoneOTP(phone) { otpVerified ->
        if (otpVerified) {
            // Step 2: Create email account
            auth.createUserWithEmailAndPassword(email, password)
                .addOnCompleteListener { task ->
                    if (task.isSuccessful) {
                        // Step 3: Link phone credential
                        linkPhoneNumber(phone)
                        // Step 4: Send email verification
                        sendEmailVerification()
                        // Navigate to profile creation
                        navigateToProfileCreation()
                    }
                }
        }
    }
}

fun loginWithEmail(email: String, password: String) {
    auth.signInWithEmailAndPassword(email, password)
        .addOnCompleteListener { task ->
            if (task.isSuccessful) {
                // Check if email is verified
                if (auth.currentUser?.isEmailVerified == true) {
                    navigateToRoleBasedDashboard()
                } else {
                    showEmailVerificationDialog()
                }
            }
        }
}

fun resetPassword(email: String) {
    auth.sendPasswordResetEmail(email)
        .addOnCompleteListener { task ->
            if (task.isSuccessful) {
                showMessage("Password reset link sent to email")
            }
        }
}
```

**Validation:**
- Email format validation
- Password minimum 8 characters (1 uppercase, 1 lowercase, 1 number, 1 special char)
- Phone number verification mandatory
- Email verification sent after registration

**Navigation:**
- Login successful → Dashboard
- Sign up successful → Profile Creation Screen
- Forgot password → Password reset email sent

---

### SCREEN 5: PROFILE CREATION SCREEN (DONOR)
**File Name:** `DonorProfileCreationActivity.kt`

**Purpose:** Complete donor profile setup

**UI Components:**
```xml
<ScrollView>
  <Layout>
    <Title>Complete Your Donor Profile</Title>
    <ProgressBar value="0/6"/>
    
    <!-- Profile Photo -->
    <CircleImageView id="profilePhoto"/>
    <Button>Upload Photo</Button>
    
    <!-- Personal Information -->
    <TextInputLayout>
      <EditText hint="Full Name*"/>
    </TextInputLayout>
    
    <TextInputLayout>
      <EditText hint="Age*" inputType="number"/>
    </TextInputLayout>
    
    <Spinner hint="Gender*">
      <item>Male</item>
      <item>Female</item>
      <item>Other</item>
    </Spinner>
    
    <!-- Blood Group Selection -->
    <TextView>Blood Group*</TextView>
    <ChipGroup singleSelection="true">
      <Chip>A+</Chip>
      <Chip>A-</Chip>
      <Chip>B+</Chip>
      <Chip>B-</Chip>
      <Chip>O+</Chip>
      <Chip>O-</Chip>
      <Chip>AB+</Chip>
      <Chip>AB-</Chip>
    </ChipGroup>
    
    <!-- Location Information -->
    <TextView>Current Location*</TextView>
    <Button icon="location">Use Current Location</Button>
    <EditText hint="Address Line 1"/>
    <EditText hint="Address Line 2"/>
    <EditText hint="City*"/>
    <EditText hint="State*"/>
    <EditText hint="PIN Code*" inputType="number"/>
    
    <!-- Contact Information -->
    <EditText hint="Phone Number*" enabled="false"/>
    <EditText hint="Alternate Phone"/>
    <EditText hint="Email" enabled="false"/>
    
    <!-- Medical Information -->
    <TextView>Weight (kg)*</TextView>
    <SeekBar min="40" max="150"/>
    <TextView id="weightDisplay">50 kg</TextView>
    
    <CheckBox>I have donated blood before</CheckBox>
    <EditText hint="Last Donation Date" visibility="conditional"/>
    
    <TextView>Medical Conditions</TextView>
    <ChipGroup multiSelection="true">
      <Chip>Diabetes</Chip>
      <Chip>Hypertension</Chip>
      <Chip>Heart Disease</Chip>
      <Chip>None</Chip>
    </ChipGroup>
    
    <!-- Availability Settings -->
    <SwitchCompat>Available for Donation</SwitchCompat>
    <TextView>Availability Radius (km)</TextView>
    <Slider min="1" max="50" value="10"/>
    
    <!-- Emergency Contact -->
    <TextView>Emergency Contact</TextView>
    <EditText hint="Contact Name"/>
    <EditText hint="Contact Phone"/>
    
    <CheckBox>I agree to be contacted for emergency donations</CheckBox>
    <CheckBox>I certify that all information provided is accurate*</CheckBox>
    
    <Button>Complete Registration</Button>
  </Layout>
</ScrollView>
```

**Backend Implementation:**
```kotlin
data class DonorProfile(
    val userId: String = "",
    val fullName: String = "",
    val age: Int = 0,
    val gender: String = "",
    val bloodGroup: String = "",
    val phone: String = "",
    val alternatePhone: String = "",
    val email: String = "",
    val address: Address = Address(),
    val location: GeoPoint = GeoPoint(0.0, 0.0),
    val weight: Int = 0,
    val lastDonationDate: Timestamp? = null,
    val nextEligibleDate: Timestamp? = null,
    val medicalConditions: List<String> = emptyList(),
    val isAvailable: Boolean = true,
    val availabilityRadius: Int = 10,
    val emergencyContact: EmergencyContact = EmergencyContact(),
    val profilePhotoUrl: String = "",
    val createdAt: Timestamp = Timestamp.now(),
    val role: String = "donor",
    val donationCount: Int = 0,
    val rating: Float = 0.0f,
    val fcmToken: String = ""
)

data class Address(
    val line1: String = "",
    val line2: String = "",
    val city: String = "",
    val state: String = "",
    val pinCode: String = ""
)

data class EmergencyContact(
    val name: String = "",
    val phone: String = ""
)

fun saveDonorProfile(profile: DonorProfile) {
    val userId = auth.currentUser?.uid ?: return
    
    // Calculate next eligible donation date
    if (profile.lastDonationDate != null) {
        val calendar = Calendar.getInstance()
        calendar.time = profile.lastDonationDate.toDate()
        calendar.add(Calendar.DAY_OF_YEAR, 90)
        profile.nextEligibleDate = Timestamp(calendar.time)
    }
    
    // Get FCM token
    FirebaseMessaging.getInstance().token.addOnSuccessListener { token ->
        profile.fcmToken = token
        
        // Save to Firestore
        firestore.collection("users").document(userId)
            .set(profile)
            .addOnSuccessListener {
                // Create geohash for location queries
                createGeohashIndex(userId, profile.location)
                navigateToDonorDashboard()
            }
    }
}

fun getCurrentLocation(): GeoPoint {
    val fusedLocationClient = LocationServices.getFusedLocationProviderClient(this)
    fusedLocationClient.lastLocation.addOnSuccessListener { location ->
        if (location != null) {
            return GeoPoint(location.latitude, location.longitude)
        }
    }
}

fun uploadProfilePhoto(imageUri: Uri) {
    val userId = auth.currentUser?.uid ?: return
    val storageRef = storage.reference.child("profile_photos/$userId.jpg")
    
    storageRef.putFile(imageUri)
        .addOnSuccessListener {
            storageRef.downloadUrl.addOnSuccessListener { uri ->
                profilePhotoUrl = uri.toString()
            }
        }
}
```

**Validation Rules:**
- All fields marked with * are mandatory
- Age must be between 18-65
- Weight must be minimum 50 kg
- If "donated before" is checked, last donation date is mandatory
- If last donation was within 90 days, show warning but allow registration

**Navigation:**
- Complete Registration → Donor Dashboard

---

### SCREEN 6: PROFILE CREATION SCREEN (HOSPITAL STAFF)
**File Name:** `HospitalProfileCreationActivity.kt`

**Purpose:** Complete hospital staff profile

**UI Components:**
```xml
<ScrollView>
  <Layout>
    <Title>Hospital Staff Registration</Title>
    
    <!-- Personal Information -->
    <EditText hint="Full Name*"/>
    <EditText hint="Staff ID*"/>
    <EditText hint="Designation*"/>
    <EditText hint="Department*"/>
    
    <!-- Hospital Information -->
    <TextView>Hospital Details*</TextView>
    <AutoCompleteTextView hint="Search Hospital Name"/>
    <TextView>Or add new hospital:</TextView>
    
    <EditText hint="Hospital Name*"/>
    <EditText hint="Hospital Registration Number*"/>
    <EditText hint="Hospital Type*">
      <item>Government</item>
      <item>Private</item>
      <item>Trust</item>
    </EditText>
    
    <!-- Hospital Location -->
    <Button>Use Hospital Location</Button>
    <EditText hint="Hospital Address*"/>
    <EditText hint="City*"/>
    <EditText hint="State*"/>
    <EditText hint="PIN Code*"/>
    
    <!-- Contact Information -->
    <EditText hint="Hospital Phone*"/>
    <EditText hint="Emergency Contact*"/>
    <EditText hint="Blood Bank Phone"/>
    <EditText hint="Email*"/>
    
    <!-- Verification Documents -->
    <TextView>Upload Verification Documents*</TextView>
    <Button>Upload Staff ID Card</Button>
    <ImageView id="staffIdPreview"/>
    
    <Button>Upload Hospital License</Button>
    <ImageView id="hospitalLicensePreview"/>
    
    <Button>Upload Authorization Letter</Button>
    <ImageView id="authLetterPreview"/>
    
    <!-- Available Blood Groups -->
    <TextView>Blood Groups your hospital can handle*</TextView>
    <ChipGroup multiSelection="true">
      <Chip>A+</Chip>
      <Chip>A-</Chip>
      <Chip>B+</Chip>
      <Chip>B-</Chip>
      <Chip>O+</Chip>
      <Chip>O-</Chip>
      <Chip>AB+</Chip>
      <Chip>AB-</Chip>
    </ChipGroup>
    
    <CheckBox>I certify all information is accurate*</CheckBox>
    <CheckBox>I have authorization to post emergency requests*</CheckBox>
    
    <TextView style="warning">
      Note: Your account will be activated after admin verification (24-48 hours)
    </TextView>
    
    <Button>Submit for Verification</Button>
  </Layout>
</ScrollView>
```

**Backend Implementation:**
```kotlin
data class HospitalStaffProfile(
    val userId: String = "",
    val fullName: String = "",
    val staffId: String = "",
    val designation: String = "",
    val department: String = "",
    val hospitalId: String = "",
    val hospitalName: String = "",
    val hospitalRegNumber: String = "",
    val hospitalType: String = "",
    val hospitalLocation: GeoPoint = GeoPoint(0.0, 0.0),
    val address: Address = Address(),
    val hospitalPhone: String = "",
    val emergencyContact: String = "",
    val bloodBankPhone: String = "",
    val email: String = "",
    val phone: String = "",
    val verificationDocs: VerificationDocs = VerificationDocs(),
    val availableBloodGroups: List<String> = emptyList(),
    val isVerified: Boolean = false,
    val verificationStatus: String = "pending", // pending, approved, rejected
    val role: String = "hospital_staff",
    val createdAt: Timestamp = Timestamp.now(),
    val fcmToken: String = ""
)

data class VerificationDocs(
    val staffIdUrl: String = "",
    val hospitalLicenseUrl: String = "",
    val authLetterUrl: String = ""
)

fun saveHospitalStaffProfile(profile: HospitalStaffProfile) {
    val userId = auth.currentUser?.uid ?: return
    
    // Get FCM token
    FirebaseMessaging.getInstance().token.addOnSuccessListener { token ->
        profile.fcmToken = token
        profile.verificationStatus = "pending"
        
        // Save to Firestore
        firestore.collection("users").document(userId)
            .set(profile)
            .addOnSuccessListener {
                // Create hospital document if new
                createOrUpdateHospital(profile)
                
                // Notify admin for verification
                notifyAdminForVerification(userId)
                
                // Navigate to pending verification screen
                navigateToPendingVerificationScreen()
            }
    }
}

fun createOrUpdateHospital(staffProfile: HospitalStaffProfile) {
    val hospitalData = hashMapOf(
        "name" to staffProfile.hospitalName,
        "regNumber" to staffProfile.hospitalRegNumber,
        "type" to staffProfile.hospitalType,
        "location" to staffProfile.hospitalLocation,
        "address" to staffProfile.address,
        "phone" to staffProfile.hospitalPhone,
        "emergencyContact" to staffProfile.emergencyContact,
        "bloodBankPhone" to staffProfile.bloodBankPhone,
        "availableBloodGroups" to staffProfile.availableBloodGroups,
        "updatedAt" to Timestamp.now()
    )
    
    if (staffProfile.hospitalId.isEmpty()) {
        // Create new hospital
        firestore.collection("hospitals")
            .add(hospitalData)
            .addOnSuccessListener { documentRef ->
                // Update staff profile with hospital ID
                firestore.collection("users").document(staffProfile.userId)
                    .update("hospitalId", documentRef.id)
            }
    } else {
        // Update existing hospital
        firestore.collection("hospitals").document(staffProfile.hospitalId)
            .update(hospitalData)
    }
}

fun uploadVerificationDoc(docType: String, imageUri: Uri) {
    val userId = auth.currentUser?.uid ?: return
    val storageRef = storage.reference.child("verification_docs/$userId/$docType.jpg")
    
    storageRef.putFile(imageUri)
        .addOnSuccessListener {
            storageRef.downloadUrl.addOnSuccessListener { uri ->
                when(docType) {
                    "staff_id" -> staffIdUrl = uri.toString()
                    "hospital_license" -> hospitalLicenseUrl = uri.toString()
                    "auth_letter" -> authLetterUrl = uri.toString()
                }
            }
        }
}
```

**Validation:**
- All mandatory fields must be filled
- Hospital registration number must be valid format
- All three verification documents must be uploaded
- Email format validation
- Phone number validation

**Navigation:**
- Submit → Pending Verification Screen

---

### SCREEN 7: DONOR DASHBOARD
**File Name:** `DonorDashboardActivity.kt`

**Purpose:** Main screen for donors

**UI Components:**
```xml
<CoordinatorLayout>
  <!-- App Bar -->
  <AppBarLayout>
    <Toolbar>
      <ImageView id="profilePhoto" clickable="true"/>
      <TextView id="userName">Hello, John</TextView>
      <IconButton id="notifications"/>
      <IconButton id="menu"/>
    </Toolbar>
  </AppBarLayout>
  
  <!-- Main Content -->
  <NestedScrollView>
    <!-- Status Card -->
    <CardView elevation="4dp">
      <LinearLayout>
        <TextView>Donation Status</TextView>
        <SwitchCompat id="availabilityToggle">Available for Donation</SwitchCompat>
        
        <LinearLayout orientation="horizontal">
          <InfoChip>
            <Icon>blood_drop</Icon>
            <TextView>Blood Group: O-</TextView>
          </InfoChip>
          
          <InfoChip>
            <Icon>calendar</Icon>
            <TextView>Next Eligible: 15 Jan 2024</TextView>
          </InfoChip>
        </LinearLayout>
        
        <!-- Eligibility Countdown -->
        <ProgressBar 
          style="horizontal" 
          progress="45"
          max="90"/>
        <TextView>45 days since last donation</TextView>
      </LinearLayout>
    </CardView>
    
    <!-- Quick Stats -->
    <LinearLayout orientation="horizontal">
      <StatsCard>
        <TextView>12</TextView>
        <TextView>Lives Saved</TextView>
      </StatsCard>
      
      <StatsCard>
        <TextView>4.8★</TextView>
        <TextView>Rating</TextView>
      </StatsCard>
      
      <StatsCard>
        <TextView>5 km</TextView>
        <TextView>Avg Distance</TextView>
      </StatsCard>
    </LinearLayout>
    
    <!-- Active Requests Section -->
    <TextView>Emergency Requests Nearby</TextView>
    <RecyclerView id="emergencyRequestsList">
      <!-- Emergency Request Card Item -->
      <CardView>
        <LinearLayout>
          <Badge color="red">URGENT</Badge>
          <TextView>Government Hospital</TextView>
          <TextView>Blood Group: O- (2 units)</TextView>
          <TextView>📍 2.3 km away</TextView>
          <TextView>⏱️ Posted 15 minutes ago</TextView>
          <TextView>Contact: +91-98765-43210</TextView>
          
          <LinearLayout orientation="horizontal">
            <Button style="outlined">Decline</Button>
            <Button style="filled" color="red">Accept</Button>
          </LinearLayout>
        </LinearLayout>
      </CardView>
    </RecyclerView>
    
    <!-- Quick Actions -->
    <TextView>Quick Actions</TextView>
    <GridLayout columns="2">
      <ActionCard>
        <Icon>history</Icon>
        <TextView>Donation History</TextView>
      </ActionCard>
      
      <ActionCard>
        <Icon>location</Icon>
        <TextView>Nearby Hospitals</TextView>
      </ActionCard>
      
      <ActionCard>
        <Icon>people</Icon>
        <TextView>Find Donors</TextView>
      </ActionCard>
      
      <ActionCard>
        <Icon>campaign</Icon>
        <TextView>Donation Camps</TextView>
      </ActionCard>
    </GridLayout>
    
    <!-- Recent Activity -->
    <TextView>Recent Activity</TextView>
    <RecyclerView id="activityList">
      <ActivityItem>
        <Icon>check_circle</Icon>
        <TextView>Donated at City Hospital</TextView>
        <TextView>15 Nov 2023</TextView>
      </ActivityItem>
    </RecyclerView>
  </NestedScrollView>
  
  <!-- Bottom Navigation -->
  <BottomNavigationView>
    <item icon="home" title="Home"/>
    <item icon="search" title="Requests"/>
    <item icon="history" title="History"/>
    <item icon="person" title="Profile"/>
  </BottomNavigationView>
</CoordinatorLayout>
```

**Backend Implementation:**
```kotlin
class DonorDashboardViewModel : ViewModel() {
    
    private val _donorProfile = MutableLiveData<DonorProfile>()
    val donorProfile: LiveData<DonorProfile> = _donorProfile
    
    private val _emergencyRequests = MutableLiveData<List<EmergencyRequest>>()
    val emergencyRequests: LiveData<List<EmergencyRequest>> = _emergencyRequests
    
    private val _donationHistory = MutableLiveData<List<Donation>>()
    val donationHistory: LiveData<List<Donation>> = _donationHistory
    
    init {
        loadDonorProfile()
        loadEmergencyRequests()
        loadDonationHistory()
        setupRealtimeListeners()
    }
    
    fun loadDonorProfile() {
        val userId = FirebaseAuth.getInstance().currentUser?.uid ?: return
        
        firestore.collection("users").document(userId)
            .get()
            .addOnSuccessListener { document ->
                val profile = document.toObject<DonorProfile>()
                _donorProfile.value = profile
                
                // Calculate eligibility status
                calculateEligibilityStatus(profile)
            }
    }
    
    fun loadEmergencyRequests() {
        val userId = FirebaseAuth.getInstance().currentUser?.uid ?: return
        
        firestore.collection("users").document(userId)
            .get()
            .addOnSuccessListener { userDoc ->
                val profile = userDoc.toObject<DonorProfile>() ?: return@addOnSuccessListener
                
                // Query emergency requests matching:
                // 1. Blood group
                // 2. Within availability radius
                // 3. Status = active
                // 4. Donor is eligible (90-day rule)
                
                val userLocation = profile.location
                val bloodGroup = profile.bloodGroup
                val radius = profile.availabilityRadius
                
                firestore.collection("emergency_requests")
                    .whereEqualTo("bloodGroup", bloodGroup)
                    .whereEqualTo("status", "active")
                    .orderBy("createdAt", Query.Direction.DESCENDING)
                    .get()
                    .addOnSuccessListener { documents ->
                        val requests = documents.toObjects<EmergencyRequest>()
                        
                        // Filter by distance
                        val nearbyRequests = requests.filter { request ->
                            val distance = calculateDistance(
                                userLocation,
                                request.hospitalLocation
                            )
                            distance <= radius
                        }
                        
                        _emergencyRequests.value = nearbyRequests
                    }
            }
    }
    
    fun setupRealtimeListeners() {
        val userId = FirebaseAuth.getInstance().currentUser?.uid ?: return
        
        // Listen for new emergency requests
        firestore.collection("emergency_requests")
            .whereEqualTo("status", "active")
            .addSnapshotListener { snapshots, error ->
                if (error != null) return@addSnapshotListener
                
                snapshots?.documentChanges?.forEach { change ->
                    if (change.type == DocumentChange.Type.ADDED) {
                        val request = change.document.toObject<EmergencyRequest>()
                        checkAndNotifyDonor(request)
                    }
                }
            }
    }
    
    fun calculateEligibilityStatus(profile: DonorProfile?) {
        profile?.let {
            if (it.lastDonationDate != null) {
                val daysSinceLastDonation = calculateDaysBetween(
                    it.lastDonationDate.toDate(),
                    Date()
                )
                
                val isEligible = daysSinceLastDonation >= 90
                val daysRemaining = if (isEligible) 0 else 90 - daysSinceLastDonation
                
                // Update UI
                _eligibilityStatus.value = EligibilityStatus(
                    isEligible = isEligible,
                    daysSinceLastDonation = daysSinceLastDonation,
                    daysRemaining = daysRemaining,
                    nextEligibleDate = it.nextEligibleDate?.toDate()
                )
            }
        }
    }
    
    fun toggleAvailability(isAvailable: Boolean) {
        val userId = FirebaseAuth.getInstance().currentUser?.uid ?: return
        
        firestore.collection("users").document(userId)
            .update("isAvailable", isAvailable)
            .addOnSuccessListener {
                _donorProfile.value?.isAvailable = isAvailable
            }
    }
    
    fun acceptEmergencyRequest(requestId: String) {
        val userId = FirebaseAuth.getInstance().currentUser?.uid ?: return
        
        // Create response
        val response = hashMapOf(
            "requestId" to requestId,
            "donorId" to userId,
            "status" to "accepted",
            "timestamp" to Timestamp.now()
        )
        
        firestore.collection("request_responses")
            .add(response)
            .addOnSuccessListener {
                // Notify hospital
                notifyHospitalOfAcceptance(requestId, userId)
                
                // Navigate to request details
                navigateToRequestDetails(requestId)
            }
    }
    
    fun calculateDistance(point1: GeoPoint, point2: GeoPoint): Double {
        val earthRadius = 6371.0 // km
        
        val lat1Rad = Math.toRadians(point1.latitude)
        val lat2Rad = Math.toRadians(point2.latitude)
        val deltaLat = Math.toRadians(point2.latitude - point1.latitude)
        val deltaLon = Math.toRadians(point2.longitude - point1.longitude)
        
        val a = sin(deltaLat / 2) * sin(deltaLat / 2) +
                cos(lat1Rad) * cos(lat2Rad) *
                sin(deltaLon / 2) * sin(deltaLon / 2)
        
        val c = 2 * atan2(sqrt(a), sqrt(1 - a))
        
        return earthRadius * c
    }
}

data class EligibilityStatus(
    val isEligible: Boolean,
    val daysSinceLastDonation: Int,
    val daysRemaining: Int,
    val nextEligibleDate: Date?
)

data class EmergencyRequest(
    val id: String = "",
    val hospitalId: String = "",
    val hospitalName: String = "",
    val hospitalLocation: GeoPoint = GeoPoint(0.0, 0.0),
    val bloodGroup: String = "",
    val unitsRequired: Int = 1,
    val urgencyLevel: String = "urgent", // urgent, critical
    val patientName: String = "",
    val contactPerson: String = "",
    val contactPhone: String = "",
    val additionalNotes: String = "",
    val status: String = "active", // active, fulfilled, cancelled
    val createdAt: Timestamp = Timestamp.now(),
    val createdBy: String = "",
    val expiresAt: Timestamp? = null,
    val respondedDonors: List<String> = emptyList(),
    val acceptedDonors: List<String> = emptyList()
)
```

**Real-time Features:**
- Firestore listeners for new emergency requests
- Auto-refresh donation eligibility countdown
- Live notification badge updates
- Real-time availability toggle sync

**Navigation:**
- Notifications icon → Notifications Screen
- Profile photo → Profile Screen
- Emergency Request card → Request Details Screen
- Donation History → History Screen
- Nearby Hospitals → Hospital List Screen
- Find Donors → Donor Directory Screen
- Bottom Nav → Respective screens

---

### SCREEN 8: HOSPITAL DASHBOARD
**File Name:** `HospitalDashboardActivity.kt`

**Purpose:** Main screen for hospital staff

**UI Components:**
```xml
<CoordinatorLayout>
  <!-- App Bar -->
  <AppBarLayout>
    <Toolbar>
      <TextView id="hospitalName">City Government Hospital</TextView>
      <IconButton id="notifications"/>
      <IconButton id="menu"/>
    </Toolbar>
  </AppBarLayout>
  
  <!-- Main Content -->
  <NestedScrollView>
    <!-- Quick Stats -->
    <LinearLayout orientation="horizontal">
      <StatsCard color="green">
        <TextView>23</TextView>
        <TextView>Active Donors</TextView>
      </StatsCard>
      
      <StatsCard color="orange">
        <TextView>5</TextView>
        <TextView>Pending Requests</TextView>
      </StatsCard>
      
      <StatsCard color="blue">
        <TextView>156</TextView>
        <TextView>Total Donations</TextView>
      </StatsCard>
    </LinearLayout>
    
    <!-- Emergency Request Button -->
    <Button 
      style="filled" 
      color="red" 
      size="large"
      icon="emergency">
      POST EMERGENCY REQUEST
    </Button>
    
    <!-- Active Requests -->
    <TextView>Your Active Requests</TextView>
    <RecyclerView id="activeRequestsList">
      <CardView>
        <LinearLayout>
          <Badge color="red">CRITICAL</Badge>
          <TextView>O- Blood Required (2 units)</TextView>
          <TextView>Patient: Emergency Case #1234</TextView>
          <TextView>Posted: 30 minutes ago</TextView>
          <TextView>Expires: 2 hours</TextView>
          
          <LinearLayout orientation="horizontal">
            <Chip>
              <Icon>person</Icon>
              <TextView>12 Donors Notified</TextView>
            </Chip>
            <Chip>
              <Icon>check</Icon>
              <TextView>3 Accepted</TextView>
            </Chip>
          </LinearLayout>
          
          <LinearLayout orientation="horizontal">
            <Button style="outlined">View Responses</Button>
            <Button style="filled">Mark Fulfilled</Button>
          </LinearLayout>
        </LinearLayout>
      </CardView>
    </RecyclerView>
    
    <!-- Available Donors Nearby -->
    <LinearLayout orientation="horizontal">
      <TextView>Available Donors Nearby</TextView>
      <IconButton id="filterDonors"/>
    </LinearLayout>
    
    <RecyclerView id="availableDonorsList">
      <CardView>
        <LinearLayout>
          <CircleImageView src="profile_photo"/>
          <TextView>John Doe</TextView>
          <Chip>O-</Chip>
          <TextView>📍 1.2 km away</TextView>
          <RatingBar rating="4.8"/>
          <TextView>Last donation: 120 days ago</TextView>
          <TextView>Donations: 8</TextView>
          
          <LinearLayout orientation="horizontal">
            <Button icon="phone">Call</Button>
            <Button icon="send">Send Request</Button>
          </LinearLayout>
        </LinearLayout>
      </CardView>
    </RecyclerView>
    
    <!-- Quick Actions -->
    <TextView>Quick Actions</TextView>
    <GridLayout columns="2">
      <ActionCard>
        <Icon>history</Icon>
        <TextView>Request History</TextView>
      </ActionCard>
      
      <ActionCard>
        <Icon>inventory</Icon>
        <TextView>Blood Stock</TextView>
      </ActionCard>
      
      <ActionCard>
        <Icon>people</Icon>
        <TextView>Donor Directory</TextView>
      </ActionCard>
      
      <ActionCard>
        <Icon>analytics</Icon>
        <TextView>Reports</TextView>
      </ActionCard>
    </GridLayout>
  </NestedScrollView>
  
  <!-- Floating Action Button -->
  <FloatingActionButton 
    icon="add"
    text="Emergency Request"/>
  
  <!-- Bottom Navigation -->
  <BottomNavigationView>
    <item icon="home" title="Home"/>
    <item icon="search" title="Donors"/>
    <item icon="history" title="Requests"/>
    <item icon="person" title="Profile"/>
  </BottomNavigationView>
</CoordinatorLayout>
```

**Backend Implementation:**
```kotlin
class HospitalDashboardViewModel : ViewModel() {
    
    private val _hospitalProfile = MutableLiveData<HospitalStaffProfile>()
    val hospitalProfile: LiveData<HospitalStaffProfile> = _hospitalProfile
    
    private val _activeRequests = MutableLiveData<List<EmergencyRequest>>()
    val activeRequests: LiveData<List<EmergencyRequest>> = _activeRequests
    
    private val _availableDonors = MutableLiveData<List<DonorProfile>>()
    val availableDonors: LiveData<List<DonorProfile>> = _availableDonors
    
    private val _statistics = MutableLiveData<HospitalStatistics>()
    val statistics: LiveData<HospitalStatistics> = _statistics
    
    init {
        loadHospitalProfile()
        loadActiveRequests()
        loadAvailableDonors()
        loadStatistics()
        setupRealtimeListeners()
    }
    
    fun loadActiveRequests() {
        val userId = FirebaseAuth.getInstance().currentUser?.uid ?: return
        
        firestore.collection("emergency_requests")
            .whereEqualTo("createdBy", userId)
            .whereEqualTo("status", "active")
            .orderBy("createdAt", Query.Direction.DESCENDING)
            .addSnapshotListener { snapshots, error ->
                if (error != null) return@addSnapshotListener
                
                val requests = snapshots?.toObjects<EmergencyRequest>() ?: emptyList()
                _activeRequests.value = requests
                
                // Update statistics
                updateRequestStatistics(requests)
            }
    }
    
    fun loadAvailableDonors(bloodGroup: String? = null, maxDistance: Int = 50) {
        firestore.collection("users").document(userId)
            .get()
            .addOnSuccessListener { userDoc ->
                val hospitalProfile = userDoc.toObject<HospitalStaffProfile>()
                val hospitalLocation = hospitalProfile?.hospitalLocation ?: return@addOnSuccessListener
                
                var query = firestore.collection("users")
                    .whereEqualTo("role", "donor")
                    .whereEqualTo("isAvailable", true)
                
                if (bloodGroup != null) {
                    query = query.whereEqualTo("bloodGroup", bloodGroup)
                }
                
                query.get().addOnSuccessListener { documents ->
                    val donors = documents.toObjects<DonorProfile>()
                    
                    // Filter by distance and eligibility
                    val availableDonors = donors.filter { donor ->
                        val distance = calculateDistance(hospitalLocation, donor.location)
                        val isEligible = checkDonorEligibility(donor)
                        
                        distance <= maxDistance && isEligible
                    }.sortedBy { donor ->
                        calculateDistance(hospitalLocation, donor.location)
                    }
                    
                    _availableDonors.value = availableDonors
                }
            }
    }
    
    fun checkDonorEligibility(donor: DonorProfile): Boolean {
        if (donor.nextEligibleDate == null) return true
        
        val nextEligibleDate = donor.nextEligibleDate.toDate()
        val currentDate = Date()
        
        return currentDate.after(nextEligibleDate)
    }
    
    fun loadStatistics() {
        val userId = FirebaseAuth.getInstance().currentUser?.uid ?: return
        
        // Count active donors
        // Count pending requests
        // Count total donations facilitated
        
        // This would ideally use Cloud Functions for aggregation
        val stats = HospitalStatistics(
            activeDonors = 23,
            pendingRequests = 5,
            totalDonations = 156,
            avgResponseTime = 12.5 // minutes
        )
        
        _statistics.value = stats
    }
    
    fun setupRealtimeListeners() {
        // Listen for donor responses to requests
        firestore.collection("request_responses")
            .whereEqualTo("status", "accepted")
            .addSnapshotListener { snapshots, error ->
                if (error != null) return@addSnapshotListener
                
                snapshots?.documentChanges?.forEach { change ->
                    if (change.type == DocumentChange.Type.ADDED) {
                        val response = change.document.toObject<RequestResponse>()
                        notifyHospitalOfNewResponse(response)
                    }
                }
            }
    }
    
    fun sendDirectRequest(donorId: String, bloodGroup: String, unitsRequired: Int) {
        val userId = FirebaseAuth.getInstance().currentUser?.uid ?: return
        
        // Get hospital details
        firestore.collection("users").document(userId)
            .get()
            .addOnSuccessListener { userDoc ->
                val hospitalProfile = userDoc.toObject<HospitalStaffProfile>()
                
                // Create direct request notification
                val notificationData = hashMapOf(
                    "type" to "direct_request",
                    "hospitalId" to userId,
                    "hospitalName" to hospitalProfile?.hospitalName,
                    "bloodGroup" to bloodGroup,
                    "unitsRequired" to unitsRequired,
                    "timestamp" to Timestamp.now()
                )
                
                // Get donor FCM token
                firestore.collection("users").document(donorId)
                    .get()
                    .addOnSuccessListener { donorDoc ->
                        val fcmToken = donorDoc.getString("fcmToken")
                        sendPushNotification(fcmToken, notificationData)
                    }
            }
    }
}

data class HospitalStatistics(
    val activeDonors: Int,
    val pendingRequests: Int,
    val totalDonations: Int,
    val avgResponseTime: Double
)

data class RequestResponse(
    val id: String = "",
    val requestId: String = "",
    val donorId: String = "",
    val donorName: String = "",
    val status: String = "", // accepted, declined, en_route, completed
    val timestamp: Timestamp = Timestamp.now(),
    val estimatedArrival: Timestamp? = null
)
```

**Navigation:**
- Post Emergency Request button → Create Emergency Request Screen
- Active Request card → Request Details Screen
- Available Donor card → Donor Details Screen
- Filter donors → Donor Filter Dialog
- View Responses → Request Responses Screen
- Bottom Nav → Respective screens

---

### SCREEN 9: CREATE EMERGENCY REQUEST SCREEN
**File Name:** `CreateEmergencyRequestActivity.kt`

**Purpose:** Hospital staff creates urgent blood request

**UI Components:**
```xml
<ScrollView>
  <Layout>
    <Toolbar>
      <IconButton id="back"/>
      <TextView>Create Emergency Request</TextView>
    </Toolbar>
    
    <CardView>
      <LinearLayout>
        <TextView style="title">Emergency Blood Request</TextView>
        
        <!-- Urgency Level -->
        <TextView>Urgency Level*</TextView>
        <RadioGroup>
          <RadioButton id="urgent">
            <Icon>warning</Icon>
            <TextView>Urgent (Within 6 hours)</TextView>
          </RadioButton>
          
          <RadioButton id="critical">
            <Icon>emergency</Icon>
            <TextView>Critical (Immediate - Within 1 hour)</TextView>
          </RadioButton>
        </RadioGroup>
        
        <!-- Blood Group Selection -->
        <TextView>Blood Group Required*</TextView>
        <ChipGroup singleSelection="true">
          <Chip>A+</Chip>
          <Chip>A-</Chip>
          <Chip>B+</Chip>
          <Chip>B-</Chip>
          <Chip>O+</Chip>
          <Chip>O-</Chip>
          <Chip>AB+</Chip>
          <Chip>AB-</Chip>
        </ChipGroup>
        
        <!-- Units Required -->
        <TextView>Units Required*</TextView>
        <LinearLayout orientation="horizontal">
          <IconButton id="decreaseUnits">-</IconButton>
          <TextView id="unitsDisplay">1</TextView>
          <IconButton id="increaseUnits">+</IconButton>
          <TextView>unit(s)</TextView>
        </LinearLayout>
        
        <!-- Patient Information -->
        <TextView>Patient Information</TextView>
        <EditText hint="Patient Name/ID*"/>
        <EditText hint="Age" inputType="number"/>
        <Spinner hint="Gender">
          <item>Male</item>
          <item>Female</item>
          <item>Other</item>
        </Spinner>
        
        <!-- Case Details -->
        <TextView>Case Details</TextView>
        <EditText 
          hint="Reason for requirement (e.g., Surgery, Accident, etc.)*"
          multiline="true"
          minLines="3"/>
        
        <!-- Contact Information -->
        <TextView>Contact Information</TextView>
        <EditText hint="Contact Person Name*"/>
        <EditText hint="Contact Phone*" inputType="phone"/>
        <EditText hint="Alternate Phone" inputType="phone"/>
        
        <!-- Location Information -->
        <TextView>Hospital Location</TextView>
        <TextView id="hospitalAddress">Auto-filled from profile</TextView>
        <Button style="outlined">Change Location</Button>
        
        <!-- Request Expiry -->
        <TextView>Request Valid Until*</TextView>
        <LinearLayout orientation="horizontal">
          <EditText hint="Select Date" clickable="true"/>
          <EditText hint="Select Time" clickable="true"/>
        </LinearLayout>
        
        <!-- Notification Settings -->
        <TextView>Notification Settings</TextView>
        <CheckBox checked="true">Notify all matching donors within 10 km</CheckBox>
        <CheckBox>Send SMS to donors without app</CheckBox>
        <CheckBox>Notify nearby blood banks</CheckBox>
        
        <!-- Search Radius -->
        <TextView>Search Radius</TextView>
        <Slider 
          min="1" 
          max="50" 
          value="10"
          stepSize="1"/>
        <TextView id="radiusDisplay">10 km</TextView>
        
        <!-- Additional Notes -->
        <EditText 
          hint="Additional notes or special requirements"
          multiline="true"
          minLines="2"/>
        
        <!-- Preview Section -->
        <CardView backgroundColor="lightGray">
          <TextView style="subtitle">Preview</TextView>
          <TextView id="requestPreview">
            Your request will be sent to approximately X eligible donors within Y km.
          </TextView>
        </CardView>
        
        <!-- Submit Buttons -->
        <LinearLayout orientation="horizontal">
          <Button style="outlined">Save as Draft</Button>
          <Button style="filled" color="red">Post Request</Button>
        </LinearLayout>
      </LinearLayout>
    </CardView>
  </Layout>
</ScrollView>
```

**Backend Implementation:**
```kotlin
class CreateEmergencyRequestViewModel : ViewModel() {
    
    private val _eligibleDonorsCount = MutableLiveData<Int>()
    val eligibleDonorsCount: LiveData<Int> = _eligibleDonorsCount
    
    private val _requestPreview = MutableLiveData<String>()
    val requestPreview: LiveData<String> = _requestPreview
    
    fun createEmergencyRequest(requestData: EmergencyRequestData) {
        val userId = FirebaseAuth.getInstance().currentUser?.uid ?: return
        
        // Get hospital profile
        firestore.collection("users").document(userId)
            .get()
            .addOnSuccessListener { userDoc ->
                val hospitalProfile = userDoc.toObject<HospitalStaffProfile>()
                
                // Create emergency request document
                val request = EmergencyRequest(
                    hospitalId = hospitalProfile?.hospitalId ?: "",
                    hospitalName = hospitalProfile?.hospitalName ?: "",
                    hospitalLocation = hospitalProfile?.hospitalLocation ?: GeoPoint(0.0, 0.0),
                    bloodGroup = requestData.bloodGroup,
                    unitsRequired = requestData.unitsRequired,
                    urgencyLevel = requestData.urgencyLevel,
                    patientName = requestData.patientName,
                    patientAge = requestData.patientAge,
                    patientGender = requestData.patientGender,
                    caseDetails = requestData.caseDetails,
                    contactPerson = requestData.contactPerson,
                    contactPhone = requestData.contactPhone,
                    alternatePhone = requestData.alternatePhone,
                    additionalNotes = requestData.additionalNotes,
                    status = "active",
                    createdAt = Timestamp.now(),
                    createdBy = userId,
                    expiresAt = Timestamp(requestData.expiryDate),
                    searchRadius = requestData.searchRadius,
                    notificationSettings = requestData.notificationSettings
                )
                
                // Save to Firestore
                firestore.collection("emergency_requests")
                    .add(request)
                    .addOnSuccessListener { documentRef ->
                        val requestId = documentRef.id
                        
                        // Find and notify eligible donors
                        findAndNotifyDonors(requestId, request)
                        
                        // Log activity
                        logHospitalActivity(userId, "emergency_request_created", requestId)
                        
                        // Navigate to request tracking screen
                        navigateToRequestTracking(requestId)
                    }
            }
    }
    
    fun findAndNotifyDonors(requestId: String, request: EmergencyRequest) {
        // Query eligible donors
        firestore.collection("users")
            .whereEqualTo("role", "donor")
            .whereEqualTo("bloodGroup", request.bloodGroup)
            .whereEqualTo("isAvailable", true)
            .get()
            .addOnSuccessListener { documents ->
                val donors = documents.toObjects<DonorProfile>()
                
                // Filter by distance and eligibility
                val eligibleDonors = donors.filter { donor ->
                    val distance = calculateDistance(
                        request.hospitalLocation,
                        donor.location
                    )
                    val isEligible = checkDonorEligibility(donor)
                    
                    distance <= request.searchRadius && isEligible
                }
                
                // Send notifications to all eligible donors
                eligibleDonors.forEach { donor ->
                    sendEmergencyNotification(donor, request, requestId)
                }
                
                // Update request with notified donors
                firestore.collection("emergency_requests").document(requestId)
                    .update(
                        "notifiedDonorsCount", eligibleDonors.size,
                        "notifiedDonors", eligibleDonors.map { it.userId }
                    )
                
                // Send SMS to donors if enabled
                if (request.notificationSettings.sendSMS) {
                    sendSMSNotifications(eligibleDonors, request)
                }
            }
    }
    
    fun sendEmergencyNotification(donor: DonorProfile, request: EmergencyRequest, requestId: String) {
        // Prepare FCM notification payload
        val notification = hashMapOf(
            "title" to "🚨 Emergency Blood Request",
            "body" to "${request.hospitalName} needs ${request.bloodGroup} blood (${request.unitsRequired} units)",
            "type" to "emergency_request",
            "requestId" to requestId,
            "urgencyLevel" to request.urgencyLevel,
            "hospitalName" to request.hospitalName,
            "bloodGroup" to request.bloodGroup,
            "unitsRequired" to request.unitsRequired,
            "contactPhone" to request.contactPhone,
            "distance" to calculateDistance(donor.location, request.hospitalLocation).toString(),
            "priority" to "high",
            "sound" to "emergency_alert.mp3"
        )
        
        // Send via Cloud Functions
        val fcmData = hashMapOf(
            "to" to donor.fcmToken,
            "notification" to notification,
            "data" to notification,
            "android" to hashMapOf(
                "priority" to "high",
                "notification" to hashMapOf(
                    "channel_id" to "emergency_requests",
                    "color" to "#FF0000",
                    "sound" to "emergency_alert"
                )
            )
        )
        
        // Call Cloud Function to send FCM
        functions.getHttpsCallable("sendEmergencyNotification")
            .call(fcmData)
            .addOnSuccessListener { result ->
                Log.d("FCM", "Notification sent to ${donor.fullName}")
            }
    }
    
    fun calculatePreview(
        bloodGroup: String,
        searchRadius: Int,
        hospitalLocation: GeoPoint
    ) {
        // Query to get count of eligible donors
        firestore.collection("users")
            .whereEqualTo("role", "donor")
            .whereEqualTo("bloodGroup", bloodGroup)
            .whereEqualTo("isAvailable", true)
            .get()
            .addOnSuccessListener { documents ->
                val donors = documents.toObjects<DonorProfile>()
                
                val eligibleCount = donors.count { donor ->
                    val distance = calculateDistance(hospitalLocation, donor.location)
                    val isEligible = checkDonorEligibility(donor)
                    distance <= searchRadius && isEligible
                }
                
                _eligibleDonorsCount.value = eligibleCount
                _requestPreview.value = 
                    "Your request will be sent to approximately $eligibleCount eligible donors within $searchRadius km."
            }
    }
    
    fun saveDraft(requestData: EmergencyRequestData) {
        val userId = FirebaseAuth.getInstance().currentUser?.uid ?: return
        
        firestore.collection("request_drafts")
            .document(userId)
            .set(requestData)
            .addOnSuccessListener {
                showMessage("Draft saved successfully")
            }
    }
}

data class EmergencyRequestData(
    val bloodGroup: String,
    val unitsRequired: Int,
    val urgencyLevel: String,
    val patientName: String,
    val patientAge: Int?,
    val patientGender: String?,
    val caseDetails: String,
    val contactPerson: String,
    val contactPhone: String,
    val alternatePhone: String?,
    val additionalNotes: String?,
    val expiryDate: Date,
    val searchRadius: Int,
    val notificationSettings: NotificationSettings
)

data class NotificationSettings(
    val notifyAllDonors: Boolean = true,
    val sendSMS: Boolean = false,
    val notifyBloodBanks: Boolean = false
)
```

**Validation:**
- All mandatory fields must be filled
- Units required must be between 1-10
- Expiry date must be in future
- Contact phone must be valid 10-digit number
- Real-time preview updates as user changes search radius

**Navigation:**
- Back → Hospital Dashboard
- Post Request → Request Tracking Screen
- Save Draft → Hospital Dashboard (with confirmation)

---

### SCREEN 10: REQUEST DETAILS SCREEN (Donor View)
**File Name:** `DonorRequestDetailsActivity.kt`

**Purpose:** Detailed view of emergency request for donors

**UI Components:**
```xml
<CoordinatorLayout>
  <AppBarLayout>
    <CollapsingToolbarLayout>
      <ImageView src="hospital_image"/>
      <Toolbar>
        <IconButton id="back"/>
        <IconButton id="share"/>
      </Toolbar>
    </CollapsingToolbarLayout>
  </AppBarLayout>
  
  <NestedScrollView>
    <!-- Urgency Badge -->
    <Badge 
      size="large" 
      color="red"
      animation="pulse">
      🚨 CRITICAL - IMMEDIATE RESPONSE REQUIRED
    </Badge>
    
    <!-- Hospital Information -->
    <CardView>
      <LinearLayout>
        <TextView style="title">City Government Hospital</TextView>
        <RatingBar rating="4.5"/>
        <TextView>Emergency Blood Request</TextView>
        
        <Divider/>
        
        <InfoRow>
          <Icon>blood_drop</Icon>
          <TextView>Blood Group:</TextView>
          <TextView style="bold" color="red">O-</TextView>
        </InfoRow>
        
        <InfoRow>
          <Icon>inventory</Icon>
          <TextView>Units Required:</TextView>
          <TextView style="bold">2 units</TextView>
        </InfoRow>
        
        <InfoRow>
          <Icon>timer</Icon>
          <TextView>Posted:</TextView>
          <TextView>15 minutes ago</TextView>
        </InfoRow>
        
        <InfoRow>
          <Icon>schedule</Icon>
          <TextView>Expires:</TextView>
          <TextView color="red">In 1 hour 45 minutes</TextView>
        </InfoRow>
      </LinearLayout>
    </CardView>
    
    <!-- Patient Information -->
    <CardView>
      <LinearLayout>
        <TextView style="subtitle">Patient Information</TextView>
        
        <InfoRow>
          <Icon>person</Icon>
          <TextView>Patient ID:</TextView>
          <TextView>Emergency-#1234</TextView>
        </InfoRow>
        
        <InfoRow>
          <Icon>info</Icon>
          <TextView>Reason:</TextView>
          <TextView>Major Accident - Surgery Required</TextView>
        </InfoRow>
      </LinearLayout>
    </CardView>
    
    <!-- Location & Distance -->
    <CardView>
      <LinearLayout>
        <TextView style="subtitle">Location Information</TextView>
        
        <!-- Map View -->
        <MapView 
          height="200dp"
          showDirections="true"
          markers="hospital,donor"/>
        
        <InfoRow>
          <Icon>location</Icon>
          <TextView>Distance:</TextView>
          <TextView style="bold">2.3 km</TextView>
        </InfoRow>
        
        <InfoRow>
          <Icon>directions_car</Icon>
          <TextView>Est. Travel Time:</TextView>
          <TextView>8 minutes</TextView>
        </InfoRow>
        
        <TextView style="address">
          123, MG Road, Sector 5
          Bangalore - 560001
        </TextView>
        
        <Button 
          style="outlined"
          icon="directions">
          Get Directions
        </Button>
      </LinearLayout>
    </CardView>
    
    <!-- Contact Information -->
    <CardView>
      <LinearLayout>
        <TextView style="subtitle">Contact Information</TextView>
        
        <InfoRow>
          <Icon>person</Icon>
          <TextView>Contact Person:</TextView>
          <TextView>Dr. Rajesh Kumar</TextView>
        </InfoRow>
        
        <InfoRow>
          <Icon>phone</Icon>
          <TextView>Phone:</TextView>
          <TextView>+91-98765-43210</TextView>
          <IconButton id="callButton">call</IconButton>
        </InfoRow>
        
        <InfoRow>
          <Icon>phone</Icon>
          <TextView>Alternate:</TextView>
          <TextView>+91-98765-43211</TextView>
          <IconButton id="callAlternate">call</IconButton>
        </InfoRow>
      </LinearLayout>
    </CardView>
    
    <!-- Additional Information -->
    <CardView>
      <LinearLayout>
        <TextView style="subtitle">Additional Notes</TextView>
        <TextView>
          Please arrive at the emergency ward. 
          Bring a government ID for verification.
          Parking available at Gate 2.
        </TextView>
      </LinearLayout>
    </CardView>
    
    <!-- Response Statistics -->
    <CardView>
      <LinearLayout>
        <TextView style="subtitle">Response Status</TextView>
        
        <LinearLayout orientation="horizontal">
          <StatChip>
            <Icon>notifications</Icon>
            <TextView>12 Notified</TextView>
          </StatChip>
          
          <StatChip>
            <Icon>check_circle</Icon>
            <TextView>3 Accepted</TextView>
          </StatChip>
          
          <StatChip>
            <Icon>pending</Icon>
            <TextView>9 Pending</TextView>
          </StatChip>
        </LinearLayout>
      </LinearLayout>
    </CardView>
    
    <!-- Your Eligibility Status -->
    <CardView backgroundColor="lightGreen">
      <LinearLayout>
        <Icon color="green">check_circle</Icon>
        <TextView style="subtitle">You are eligible to donate!</TextView>
        <TextView>Last donation: 120 days ago</TextView>
        <TextView>Your next eligible date: Already eligible</TextView>
      </LinearLayout>
    </CardView>
    
    <!-- Action Buttons -->
    <LinearLayout 
      orientation="horizontal"
      padding="16dp">
      <Button 
        style="outlined"
        flex="1">
        Decline
      </Button>
      
      <Button 
        style="filled"
        color="red"
        flex="2"
        icon="favorite">
        Accept & Donate
      </Button>
    </LinearLayout>
    
  </NestedScrollView>
</CoordinatorLayout>
```

**Backend Implementation:**
```kotlin
class DonorRequestDetailsViewModel : ViewModel() {
    
    private val _requestDetails = MutableLiveData<EmergencyRequest>()
    val requestDetails: LiveData<EmergencyRequest> = _requestDetails
    
    private val _hospitalDetails = MutableLiveData<HospitalStaffProfile>()
    val hospitalDetails: LiveData<HospitalStaffProfile> = _hospitalDetails
    
    private val _travelInfo = MutableLiveData<TravelInfo>()
    val travelInfo: LiveData<TravelInfo> = _travelInfo
    
    fun loadRequestDetails(requestId: String) {
        firestore.collection("emergency_requests")
            .document(requestId)
            .addSnapshotListener { snapshot, error ->
                if (error != null) return@addSnapshotListener
                
                val request = snapshot?.toObject<EmergencyRequest>()
                _requestDetails.value = request
                
                // Load hospital details
                request?.let {
                    loadHospitalDetails(it.createdBy)
                    calculateTravelInfo(it.hospitalLocation)
                }
            }
    }
    
    fun loadHospitalDetails(hospitalStaffId: String) {
        firestore.collection("users")
            .document(hospitalStaffId)
            .get()
            .addOnSuccessListener { document ->
                val profile = document.toObject<HospitalStaffProfile>()
                _hospitalDetails.value = profile
            }
    }
    
    fun calculateTravelInfo(hospitalLocation: GeoPoint) {
        val userId = FirebaseAuth.getInstance().currentUser?.uid ?: return
        
        firestore.collection("users").document(userId)
            .get()
            .addOnSuccessListener { document ->
                val donorProfile = document.toObject<DonorProfile>()
                val donorLocation = donorProfile?.location
                
                if (donorLocation != null) {
                    // Calculate distance
                    val distance = calculateDistance(donorLocation, hospitalLocation)
                    
                    // Get directions from Google Maps API
                    getDirections(donorLocation, hospitalLocation) { duration ->
                        _travelInfo.value = TravelInfo(
                            distance = distance,
                            estimatedDuration = duration,
                            mode = "driving"
                        )
                    }
                }
            }
    }
    
    fun acceptRequest(requestId: String) {
        val userId = FirebaseAuth.getInstance().currentUser?.uid ?: return
        
        // Create response
        val response = RequestResponse(
            requestId = requestId,
            donorId = userId,
            status = "accepted",
            timestamp = Timestamp.now()
        )
        
        firestore.collection("request_responses")
            .add(response)
            .addOnSuccessListener { documentRef ->
                // Update request
                firestore.collection("emergency_requests")
                    .document(requestId)
                    .update(
                        "acceptedDonors", FieldValue.arrayUnion(userId),
                        "acceptedCount", FieldValue.increment(1)
                    )
                
                // Notify hospital
                notifyHospital(requestId, userId)
                
                // Update donor status
                updateDonorStatus(userId, "en_route")
                
                // Navigate to en-route tracking screen
                navigateToEnRouteScreen(requestId)
            }
    }
    
    fun declineRequest(requestId: String, reason: String? = null) {
        val userId = FirebaseAuth.getInstance().currentUser?.uid ?: return
        
        val response = RequestResponse(
            requestId = requestId,
            donorId = userId,
            status = "declined",
            declineReason = reason,
            timestamp = Timestamp.now()
        )
        
        firestore.collection("request_responses")
            .add(response)
            .addOnSuccessListener {
                // Update request
                firestore.collection("emergency_requests")
                    .document(requestId)
                    .update(
                        "respondedDonors", FieldValue.arrayUnion(userId)
                    )
                
                showMessage("Request declined")
                navigateBack()
            }
    }
    
    fun makePhoneCall(phoneNumber: String) {
        val intent = Intent(Intent.ACTION_DIAL).apply {
            data = Uri.parse("tel:$phoneNumber")
        }
        startActivity(intent)
    }
    
    fun getDirections(from: GeoPoint, to: GeoPoint) {
        val intent = Intent(
            Intent.ACTION_VIEW,
            Uri.parse("google.navigation:q=${to.latitude},${to.longitude}")
        )
        intent.setPackage("com.google.android.apps.maps")
        startActivity(intent)
    }
}

data class TravelInfo(
    val distance: Double, // in km
    val estimatedDuration: Int, // in minutes
    val mode: String // driving, walking, transit
)
```

**Interactive Features:**
- Real-time countdown timer for expiry
- Live location tracking on map
- One-tap call functionality
- Get directions integration with Google Maps
- Real-time response count updates

**Navigation:**
- Back → Dashboard
- Accept → En-Route Tracking Screen
- Decline → Dashboard
- Get Directions → Google Maps
- Call → Phone dialer

---

### SCREEN 11: EN-ROUTE TRACKING SCREEN
**File Name:** `EnRouteTrackingActivity.kt`

**Purpose:** Track donor journey to hospital in real-time

**UI Components:**
```xml
<CoordinatorLayout>
  <!-- Full Screen Map -->
  <MapView 
    id="trackingMap"
    showTraffic="true"
    showRoute="true"/>
  
  <!-- Overlay Cards -->
  <LinearLayout 
    orientation="vertical"
    gravity="bottom">
    
    <!-- Status Card -->
    <CardView elevation="8dp">
      <LinearLayout>
        <LinearLayout orientation="horizontal">
          <Icon color="green" animation="pulse">navigation</Icon>
          <TextView style="title">En Route to Hospital</TextView>
        </LinearLayout>
        
        <ProgressBar 
          style="horizontal"
          progress="45"
          color="green"/>
        
        <InfoRow>
          <Icon>distance</Icon>
          <TextView>Remaining:</TextView>
          <TextView style="bold">1.2 km</TextView>
        </InfoRow>
        
        <InfoRow>
          <Icon>timer</Icon>
          <TextView>ETA:</TextView>
          <TextView style="bold" color="green">5 minutes</TextView>
        </InfoRow>
      </LinearLayout>
    </CardView>
    
    <!-- Hospital Info Card -->
    <CardView>
      <LinearLayout>
        <TextView>City Government Hospital</TextView>
        <TextView>Emergency Ward - Gate 2</TextView>
        
        <Button 
          icon="phone"
          style="outlined">
          Call Hospital (+91-98765-43210)
        </Button>
      </LinearLayout>
    </CardView>
    
    <!-- Quick Actions -->
    <LinearLayout orientation="horizontal">
      <Button 
        style="outlined"
        flex="1">
        SOS
      </Button>
      
      <Button 
        style="filled"
        flex="2"
        color="green">
        I've Arrived
      </Button>
    </LinearLayout>
    
  </LinearLayout>
  
  <!-- Floating Action Buttons -->
  <FloatingActionButton 
    position="top_right"
    icon="close"
    id="cancelTrip"/>
  
  <FloatingActionButton 
    position="center_right"
    icon="my_location"
    id="recenterMap"/>
    
</CoordinatorLayout>
```

**Backend Implementation:**
```kotlin
class EnRouteTrackingViewModel : ViewModel() {
    
    private val _currentLocation = MutableLiveData<LatLng>()
    val currentLocation: LiveData<LatLng> = _currentLocation
    
    private val _travelProgress = MutableLiveData<TravelProgress>()
    val travelProgress: LiveData<TravelProgress> = _travelProgress
    
    private lateinit var locationCallback: LocationCallback
    private lateinit var fusedLocationClient: FusedLocationProviderClient
    
    fun startLocationTracking(requestId: String) {
        val userId = FirebaseAuth.getInstance().currentUser?.uid ?: return
        
        fusedLocationClient = LocationServices.getFusedLocationProviderClient(context)
        
        val locationRequest = LocationRequest.create().apply {
            interval = 5000 // Update every 5 seconds
            fastestInterval = 2000
            priority = LocationRequest.PRIORITY_HIGH_ACCURACY
        }
        
        locationCallback = object : LocationCallback() {
            override fun onLocationResult(locationResult: LocationResult) {
                locationResult.lastLocation?.let { location ->
                    val currentLatLng = LatLng(location.latitude, location.longitude)
                    _currentLocation.value = currentLatLng
                    
                    // Update Firestore with current location
                    updateDonorLocation(userId, requestId, location)
                    
                    // Calculate progress
                    calculateProgress(location)
                }
            }
        }
        
        fusedLocationClient.requestLocationUpdates(
            locationRequest,
            locationCallback,
            Looper.getMainLooper()
        )
    }
    
    fun updateDonorLocation(
        donorId: String,
        requestId: String,
        location: Location
    ) {
        val locationData = hashMapOf(
            "latitude" to location.latitude,
            "longitude" to location.longitude,
            "timestamp" to Timestamp.now(),
            "accuracy" to location.accuracy,
            "speed" to location.speed
        )
        
        // Update in real-time collection
        firestore.collection("donor_locations")
            .document("${requestId}_${donorId}")
            .set(locationData, SetOptions.merge())
        
        // Update response status
        firestore.collection("request_responses")
            .whereEqualTo("requestId", requestId)
            .whereEqualTo("donorId", donorId)
            .get()
            .addOnSuccessListener { documents ->
                documents.firstOrNull()?.reference?.update(
                    "currentLocation", GeoPoint(location.latitude, location.longitude),
                    "lastLocationUpdate", Timestamp.now()
                )
            }
    }
    
    fun calculateProgress(currentLocation: Location) {
        // Get destination from request
        val requestDetails = _requestDetails.value ?: return
        val destination = requestDetails.hospitalLocation
        
        val results = FloatArray(1)
        Location.distanceBetween(
            currentLocation.latitude,
            currentLocation.longitude,
            destination.latitude,
            destination.longitude,
            results
        )
        
        val remainingDistance = results[0] / 1000.0 // Convert to km
        val estimatedTime = calculateETA(remainingDistance, currentLocation.speed)
        
        _travelProgress.value = TravelProgress(
            remainingDistance = remainingDistance,
            estimatedTimeMinutes = estimatedTime,
            progressPercentage = calculateProgressPercentage(remainingDistance)
        )
    }
    
    fun markArrived(requestId: String) {
        val userId = FirebaseAuth.getInstance().currentUser?.uid ?: return
        
        // Stop location tracking
        fusedLocationClient.removeLocationUpdates(locationCallback)
        
        // Update response status
        firestore.collection("request_responses")
            .whereEqualTo("requestId", requestId)
            .whereEqualTo("donorId", userId)
            .get()
            .addOnSuccessListener { documents ->
                documents.firstOrNull()?.reference?.update(
                    "status", "arrived",
                    "arrivedAt", Timestamp.now()
                )
                
                // Notify hospital
                notifyHospitalOfArrival(requestId, userId)
                
                // Navigate to donation confirmation screen
                navigateToDonationConfirmation(requestId)
            }
    }
    
    fun cancelTrip(requestId: String, reason: String) {
        val userId = FirebaseAuth.getInstance().currentUser?.uid ?: return
        
        // Stop location tracking
        fusedLocationClient.removeLocationUpdates(locationCallback)
        
        // Update status
        firestore.collection("request_responses")
            .whereEqualTo("requestId", requestId)
            .whereEqualTo("donorId", userId)
            .get()
            .addOnSuccessListener { documents ->
                documents.firstOrNull()?.reference?.update(
                    "status", "cancelled",
                    "cancelReason", reason,
                    "cancelledAt", Timestamp.now()
                )
                
                // Notify hospital
                notifyHospitalOfCancellation(requestId, userId, reason)
                
                navigateBack()
            }
    }
}

data class TravelProgress(
    val remainingDistance: Double,
    val estimatedTimeMinutes: Int,
    val progressPercentage: Int
)
```

**Features:**
- Real-time location tracking every 5 seconds
- Live ETA calculation based on traffic
- Route optimization with Google Maps
- Background location updates
- Battery-efficient tracking
- SOS button for emergencies

**Navigation:**
- Cancel Trip → Dashboard
- I've Arrived → Donation Confirmation Screen
- SOS → Emergency Contacts

---

### SCREEN 12: DONATION CONFIRMATION SCREEN
**File Name:** `DonationConfirmationActivity.kt`

**Purpose:** Confirm donation completion by hospital staff

**UI Components:**
```xml
<ScrollView>
  <Layout>
    <Toolbar>
      <IconButton id="back"/>
      <TextView>Donation Confirmation</TextView>
    </Toolbar>
    
    <!-- Success Animation -->
    <LottieAnimationView 
      src="success_checkmark"
      autoPlay="true"/>
    
    <TextView style="title" align="center">
      Thank You for Donating!
    </TextView>
    
    <TextView align="center">
      Your donation will save lives
    </TextView>
    
    <!-- Donation Details -->
    <CardView>
      <LinearLayout>
        <TextView style="subtitle">Donation Details</TextView>
        
        <InfoRow>
          <Icon>hospital</Icon>
          <TextView>Hospital:</TextView>
          <TextView>City Government Hospital</TextView>
        </InfoRow>
        
        <InfoRow>
          <Icon>calendar</Icon>
          <TextView>Date:</TextView>
          <TextView id="donationDate">Jan 15, 2024 - 10:30 AM</TextView>
        </InfoRow>
        
        <InfoRow>
          <Icon>blood_drop</Icon>
          <TextView>Blood Group:</TextView>
          <TextView>O-</TextView>
        </InfoRow>
        
        <InfoRow>
          <Icon>inventory</Icon>
          <TextView>Units Donated:</TextView>
          <EditText 
            inputType="number"
            hint="Enter units"
            defaultValue="1"/>
        </InfoRow>
      </LinearLayout>
    </CardView>
    
    <!-- Hospital Staff Verification -->
    <CardView>
      <LinearLayout>
        <TextView style="subtitle">Hospital Staff Verification</TextView>
        <TextView>
          Please ask the hospital staff to verify your donation
        </TextView>
        
        <EditText 
          hint="Verification Code"
          inputType="number"
          maxLength="6"/>
        
        <TextView style="caption">
          The hospital staff will provide you with a 6-digit code
        </TextView>
        
        <Button 
          style="filled"
          icon="verified">
          Verify Donation
        </Button>
      </LinearLayout>
    </CardView>
    
    <!-- Next Eligibility Information -->
    <CardView backgroundColor="lightBlue">
      <LinearLayout>
        <Icon>info</Icon>
        <TextView style="subtitle">Next Donation Eligibility</TextView>
        <TextView>
          You can donate again after 90 days
        </TextView>
        <TextView style="bold" id="nextEligibleDate">
          Next eligible date: April 15, 2024
        </TextView>
        
        <Button 
          style="outlined"
          icon="calendar_add">
          Add to Calendar
        </Button>
      </LinearLayout>
    </CardView>
    
    <!-- Post-Donation Care -->
    <CardView>
      <LinearLayout>
        <TextView style="subtitle">Post-Donation Care Tips</TextView>
        
        <ChecklistItem icon="water_drop">
          Drink plenty of fluids
        </ChecklistItem>
        
        <ChecklistItem icon="restaurant">
          Eat iron-rich foods
        </ChecklistItem>
        
        <ChecklistItem icon="self_improvement">
          Rest for 5-10 minutes
        </ChecklistItem>
        
        <ChecklistItem icon="warning">
          Avoid heavy lifting for 24 hours
        </ChecklistItem>
        
        <Button style="outlined">View Detailed Guide</Button>
      </LinearLayout>
    </CardView>
    
    <!-- Share Achievement -->
    <CardView>
      <LinearLayout>
        <TextView style="subtitle">Share Your Good Deed!</TextView>
        
        <TextView>
          You've saved lives! Share your achievement with friends and inspire others.
        </TextView>
        
        <LinearLayout orientation="horizontal">
          <IconButton>
            <Icon>facebook</Icon>
          </IconButton>
          <IconButton>
            <Icon>twitter</Icon>
          </IconButton>
          <IconButton>
            <Icon>instagram</Icon>
          </IconButton>
          <IconButton>
            <Icon>whatsapp</Icon>
          </IconButton>
        </LinearLayout>
      </LinearLayout>
    </CardView>
    
    <!-- Buttons -->
    <Button 
      style="filled"
      size="large">
      Back to Dashboard
    </Button>
    
  </Layout>
</ScrollView>
```

**Backend Implementation:**
```kotlin
class DonationConfirmationViewModel : ViewModel() {
    
    fun verifyAndRecordDonation(
        requestId: String,
        verificationCode: String,
        unitsDonated: Int
    ) {
        val userId = FirebaseAuth.getInstance().currentUser?.uid ?: return
        
        // Verify code with hospital
        firestore.collection("verification_codes")
            .whereEqualTo("code", verificationCode)
            .whereEqualTo("requestId", requestId)
            .whereEqualTo("status", "active")
            .get()
            .addOnSuccessListener { documents ->
                if (documents.isEmpty) {
                    showError("Invalid verification code")
                    return@addOnSuccessListener
                }
                
                val codeDoc = documents.first()
                
                // Record donation
                val donation = Donation(
                    donorId = userId,
                    requestId = requestId,
                    hospitalId = codeDoc.getString("hospitalId") ?: "",
                    bloodGroup = codeDoc.getString("bloodGroup") ?: "",
                    unitsDonated = unitsDonated,
                    donationDate = Timestamp.now(),
                    verificationCode = verificationCode,
                    status = "completed"
                )
                
                firestore.collection("donations")
                    .add(donation)
                    .addOnSuccessListener { donationRef ->
                        // Update donor profile
                        updateDonorProfile(userId, donationRef.id)
                        
                        // Update request status
                        updateRequestStatus(requestId, userId)
                        
                        // Invalidate verification code
                        codeDoc.reference.update("status", "used")
                        
                        // Award badges/points
                        awardDonationBadges(userId)
                        
                        showSuccess()
                    }
            }
    }
    
    fun updateDonorProfile(donorId: String, donationId: String) {
        val nextEligibleDate = Calendar.getInstance().apply {
            add(Calendar.DAY_OF_YEAR, 90)
        }.time
        
        val updates = hashMapOf<String, Any>(
            "lastDonationDate" to Timestamp.now(),
            "nextEligibleDate" to Timestamp(nextEligibleDate),
            "donationCount" to FieldValue.increment(1),
            "lastDonationId" to donationId,
            "isAvailable" to false // Mark unavailable for 90 days
        )
        
        firestore.collection("users")
            .document(donorId)
            .update(updates)
    }
    
    fun updateRequestStatus(requestId: String, donorId: String) {
        // Check if request is fulfilled
        firestore.collection("emergency_requests")
            .document(requestId)
            .get()
            .addOnSuccessListener { doc ->
                val request = doc.toObject<EmergencyRequest>()
                val unitsRequired = request?.unitsRequired ?: 0
                
                // Count total units donated
                firestore.collection("donations")
                    .whereEqualTo("requestId", requestId)
                    .whereEqualTo("status", "completed")
                    .get()
                    .addOnSuccessListener { donations ->
                        val totalUnits = donations.sumOf { 
                            it.getLong("unitsDonated")?.toInt() ?: 0
                        }
                        
                        if (totalUnits >= unitsRequired) {
                            // Mark request as fulfilled
                            firestore.collection("emergency_requests")
                                .document(requestId)
                                .update(
                                    "status", "fulfilled",
                                    "fulfilledAt", Timestamp.now(),
                                    "totalUnitsCollected", totalUnits
                                )
                            
                            // Notify all donors who responded
                            notifyRequestFulfillment(requestId)
                        }
                    }
            }
    }
    
    fun awardDonationBadges(donorId: String) {
        firestore.collection("users")
            .document(donorId)
            .get()
            .addOnSuccessListener { doc ->
                val donationCount = doc.getLong("donationCount")?.toInt() ?: 0
                
                val badges = mutableListOf<String>()
                
                when {
                    donationCount >= 50 -> badges.add("Hero")
                    donationCount >= 25 -> badges.add("Champion")
                    donationCount >= 10 -> badges.add("Warrior")
                    donationCount >= 5 -> badges.add("Supporter")
                    donationCount >= 1 -> badges.add("First Time Donor")
                }
                
                if (badges.isNotEmpty()) {
                    firestore.collection("users")
                        .document(donorId)
                        .update("badges", badges)
                    
                    showBadgeUnlocked(badges.last())
                }
            }
    }
    
    fun addToCalendar(nextEligibleDate: Date) {
        val intent = Intent(Intent.ACTION_INSERT).apply {
            data = CalendarContract.Events.CONTENT_URI
            putExtra(CalendarContract.Events.TITLE, "Eligible for Blood Donation")
            putExtra(CalendarContract.Events.DESCRIPTION, "You can donate blood again!")
            putExtra(CalendarContract.EXTRA_EVENT_BEGIN_TIME, nextEligibleDate.time)
            putExtra(CalendarContract.EXTRA_EVENT_ALL_DAY, true)
        }
        startActivity(intent)
    }
    
    fun shareAchievement() {
        val shareText = """
            I just donated blood and saved lives! 💉
            Join me in supporting Jeeva-Bindu - Blood Donor Directory.
            Download the app and become a life-saver too!
            #BloodDonation #SaveLives #JeevaBindu
        """.trimIndent()
        
        val shareIntent = Intent().apply {
            action = Intent.ACTION_SEND
            type = "text/plain"
            putExtra(Intent.EXTRA_TEXT, shareText)
        }
        startActivity(Intent.createChooser(shareIntent, "Share via"))
    }
}

data class Donation(
    val id: String = "",
    val donorId: String = "",
    val requestId: String = "",
    val hospitalId: String = "",
    val bloodGroup: String = "",
    val unitsDonated: Int = 1,
    val donationDate: Timestamp = Timestamp.now(),
    val verificationCode: String = "",
    val status: String = "completed",
    val donorRating: Float? = null,
    val hospitalRating: Float? = null,
    val notes: String = ""
)
```

**Validation:**
- Verification code must be 6 digits
- Units donated must be between 1-3
- Code must match active verification code for this request

**Navigation:**
- Verify Donation → Success (stay on screen)
- Back to Dashboard → Donor Dashboard
- Share → System share dialog

---

*Due to length constraints, I'll continue with the remaining critical screens in the next section...*

Would you like me to continue with:
1. Hospital Request Tracking Screen
2. Donor/Hospital Profile Screens
3. Notifications Screen
4. Settings Screen
5. Admin Dashboard
6. Complete Backend Architecture
7. Database Schema
8. API Documentation
9. Security Implementation
10. Testing Procedures

Let me know which sections you'd like me to detail next, and I'll provide comprehensive specifications for each!# JEEVA-BINDU - COMPLETE SOP DOCUMENT (PART 2)

---

## SCREEN 13: HOSPITAL REQUEST TRACKING SCREEN
**File Name:** `HospitalRequestTrackingActivity.kt`

**Purpose:** Real-time tracking of emergency blood request with donor responses

### UI Components:
```xml
<CoordinatorLayout>
  <!-- App Bar -->
  <AppBarLayout>
    <CollapsingToolbarLayout>
      <Toolbar>
        <IconButton id="back"/>
        <TextView>Request #ER-2024-001</TextView>
        <IconButton id="edit"/>
        <IconButton id="menu"/>
      </Toolbar>
      
      <!-- Status Banner -->
      <LinearLayout backgroundColor="orange">
        <Icon animation="pulse">hourglass</Icon>
        <TextView style="bold">ACTIVE - Searching for Donors</TextView>
      </LinearLayout>
    </CollapsingToolbarLayout>
  </AppBarLayout>
  
  <NestedScrollView>
    <!-- Request Summary Card -->
    <CardView elevation="4dp">
      <LinearLayout>
        <TextView style="title">Emergency Request Details</TextView>
        
        <LinearLayout orientation="horizontal">
          <InfoCard flex="1">
            <Icon>blood_drop</Icon>
            <TextView style="caption">Blood Group</TextView>
            <TextView style="h3" color="red">O-</TextView>
          </InfoCard>
          
          <InfoCard flex="1">
            <Icon>inventory</Icon>
            <TextView style="caption">Units Needed</TextView>
            <TextView style="h3">2</TextView>
          </InfoCard>
          
          <InfoCard flex="1">
            <Icon>timer</Icon>
            <TextView style="caption">Time Remaining</TextView>
            <TextView style="h3" id="countdown">1h 45m</TextView>
          </InfoCard>
        </LinearLayout>
        
        <Divider/>
        
        <InfoRow>
          <Icon>person</Icon>
          <TextView>Patient ID:</TextView>
          <TextView>Emergency-#1234</TextView>
        </InfoRow>
        
        <InfoRow>
          <Icon>schedule</Icon>
          <TextView>Posted:</TextView>
          <TextView>Today, 10:30 AM</TextView>
        </InfoRow>
        
        <InfoRow>
          <Icon>location</Icon>
          <TextView>Location:</TextView>
          <TextView>Emergency Ward - Gate 2</TextView>
        </InfoRow>
      </LinearLayout>
    </CardView>
    
    <!-- Response Statistics -->
    <CardView>
      <LinearLayout>
        <TextView style="subtitle">Response Statistics</TextView>
        
        <!-- Progress Indicator -->
        <LinearLayout orientation="horizontal">
          <ProgressCircle 
            value="12" 
            max="12" 
            color="blue">
            <TextView style="h2">12</TextView>
            <TextView style="caption">Notified</TextView>
          </ProgressCircle>
          
          <ProgressCircle 
            value="3" 
            max="12" 
            color="green">
            <TextView style="h2">3</TextView>
            <TextView style="caption">Accepted</TextView>
          </ProgressCircle>
          
          <ProgressCircle 
            value="2" 
            max="12" 
            color="orange">
            <TextView style="h2">2</TextView>
            <TextView style="caption">En Route</TextView>
          </ProgressCircle>
          
          <ProgressCircle 
            value="7" 
            max="12" 
            color="gray">
            <TextView style="h2">7</TextView>
            <TextView style="caption">Pending</TextView>
          </ProgressCircle>
        </LinearLayout>
        
        <!-- Timeline -->
        <TextView style="subtitle" marginTop="16dp">Activity Timeline</TextView>
        <RecyclerView id="activityTimeline">
          <TimelineItem>
            <TimelineDot color="blue"/>
            <LinearLayout>
              <TextView style="bold">Request Posted</TextView>
              <TextView style="caption">10:30 AM</TextView>
              <TextView>Notified 12 eligible donors within 10 km</TextView>
            </LinearLayout>
          </TimelineItem>
          
          <TimelineItem>
            <TimelineDot color="green"/>
            <LinearLayout>
              <TextView style="bold">First Response Received</TextView>
              <TextView style="caption">10:32 AM</TextView>
              <TextView>Rajesh Kumar accepted the request</TextView>
            </LinearLayout>
          </TimelineItem>
          
          <TimelineItem>
            <TimelineDot color="orange"/>
            <LinearLayout>
              <TextView style="bold">Donor En Route</TextView>
              <TextView style="caption">10:35 AM</TextView>
              <TextView>Rajesh Kumar is on the way (ETA: 8 min)</TextView>
            </LinearLayout>
          </TimelineItem>
        </RecyclerView>
      </LinearLayout>
    </CardView>
    
    <!-- Live Donor Tracking Map -->
    <CardView>
      <LinearLayout>
        <TextView style="subtitle">Live Donor Tracking</TextView>
        
        <MapView 
          height="300dp"
          showTraffic="true">
          <!-- Hospital Marker -->
          <Marker 
            position="hospitalLocation"
            icon="hospital"
            color="red"/>
          
          <!-- Donor Markers -->
          <Marker 
            position="donor1Location"
            icon="person_pin"
            color="green"
            label="Rajesh (En Route)"/>
          
          <Marker 
            position="donor2Location"
            icon="person_pin"
            color="blue"
            label="Priya (Accepted)"/>
        </MapView>
        
        <Button 
          style="outlined"
          icon="fullscreen">
          View Full Map
        </Button>
      </LinearLayout>
    </CardView>
    
    <!-- Donor Responses List -->
    <TextView style="subtitle">Donor Responses</TextView>
    
    <!-- Tabs for filtering -->
    <TabLayout>
      <Tab>All (12)</Tab>
      <Tab>Accepted (3)</Tab>
      <Tab>En Route (2)</Tab>
      <Tab>Declined (2)</Tab>
      <Tab>Pending (7)</Tab>
    </TabLayout>
    
    <RecyclerView id="donorResponsesList">
      <!-- Accepted Donor Card -->
      <CardView borderColor="green">
        <LinearLayout>
          <Badge color="green">EN ROUTE</Badge>
          
          <LinearLayout orientation="horizontal">
            <CircleImageView src="profile_photo"/>
            
            <LinearLayout flex="1">
              <TextView style="bold">Rajesh Kumar</TextView>
              <RatingBar rating="4.8" size="small"/>
              <TextView style="caption">8 successful donations</TextView>
              
              <Chip>
                <Icon>blood_drop</Icon>
                <TextView>O-</TextView>
              </Chip>
            </LinearLayout>
          </LinearLayout>
          
          <!-- Live Status -->
          <LinearLayout 
            backgroundColor="lightGreen"
            padding="8dp"
            cornerRadius="8dp">
            <Icon color="green">navigation</Icon>
            <TextView>1.2 km away - ETA 5 minutes</TextView>
          </LinearLayout>
          
          <InfoRow>
            <Icon>schedule</Icon>
            <TextView>Accepted at:</TextView>
            <TextView>10:32 AM (3 min ago)</TextView>
          </InfoRow>
          
          <InfoRow>
            <Icon>phone</Icon>
            <TextView>Contact:</TextView>
            <TextView>+91-98765-43210</TextView>
            <IconButton id="callDonor">call</IconButton>
          </InfoRow>
          
          <!-- Quick Actions -->
          <LinearLayout orientation="horizontal">
            <Button 
              style="outlined"
              icon="location">
              Track Live
            </Button>
            
            <Button 
              style="outlined"
              icon="message">
              Send SMS
            </Button>
            
            <Button 
              style="filled"
              color="green"
              icon="check">
              Confirm Arrival
            </Button>
          </LinearLayout>
        </LinearLayout>
      </CardView>
      
      <!-- Accepted but not started -->
      <CardView borderColor="blue">
        <LinearLayout>
          <Badge color="blue">ACCEPTED</Badge>
          
          <LinearLayout orientation="horizontal">
            <CircleImageView src="profile_photo"/>
            
            <LinearLayout flex="1">
              <TextView style="bold">Priya Sharma</TextView>
              <RatingBar rating="5.0" size="small"/>
              <TextView style="caption">12 successful donations</TextView>
            </LinearLayout>
          </LinearLayout>
          
          <InfoRow>
            <Icon>location</Icon>
            <TextView>Distance:</TextView>
            <TextView>2.5 km away</TextView>
          </InfoRow>
          
          <InfoRow>
            <Icon>schedule</Icon>
            <TextView>Accepted at:</TextView>
            <TextView>10:34 AM (1 min ago)</TextView>
          </InfoRow>
          
          <LinearLayout 
            backgroundColor="lightBlue"
            padding="8dp">
            <Icon>info</Icon>
            <TextView>Donor has not started journey yet</TextView>
          </LinearLayout>
          
          <LinearLayout orientation="horizontal">
            <Button style="outlined" icon="phone">Call</Button>
            <Button style="outlined" icon="message">SMS</Button>
            <Button style="outlined" icon="send">Send Reminder</Button>
          </LinearLayout>
        </LinearLayout>
      </CardView>
      
      <!-- Pending Response -->
      <CardView borderColor="orange">
        <LinearLayout>
          <Badge color="orange">PENDING RESPONSE</Badge>
          
          <LinearLayout orientation="horizontal">
            <CircleImageView src="profile_photo"/>
            
            <LinearLayout flex="1">
              <TextView style="bold">Amit Patel</TextView>
              <RatingBar rating="4.5" size="small"/>
              <TextView style="caption">5 successful donations</TextView>
            </LinearLayout>
          </LinearLayout>
          
          <InfoRow>
            <Icon>location</Icon>
            <TextView>Distance:</TextView>
            <TextView>4.2 km away</TextView>
          </InfoRow>
          
          <InfoRow>
            <Icon>schedule</Icon>
            <TextView>Notified at:</TextView>
            <TextView>10:30 AM (5 min ago)</TextView>
          </InfoRow>
          
          <LinearLayout orientation="horizontal">
            <Button style="outlined" icon="phone">Call Directly</Button>
            <Button style="filled" icon="send">Send Direct Request</Button>
          </LinearLayout>
        </LinearLayout>
      </CardView>
      
      <!-- Declined Response -->
      <CardView borderColor="gray">
        <LinearLayout>
          <Badge color="gray">DECLINED</Badge>
          
          <LinearLayout orientation="horizontal">
            <CircleImageView src="profile_photo"/>
            
            <LinearLayout flex="1">
              <TextView style="bold">Suresh Reddy</TextView>
              <RatingBar rating="4.2" size="small"/>
            </LinearLayout>
          </LinearLayout>
          
          <InfoRow>
            <Icon>cancel</Icon>
            <TextView>Declined at:</TextView>
            <TextView>10:31 AM</TextView>
          </InfoRow>
          
          <InfoRow>
            <Icon>comment</Icon>
            <TextView>Reason:</TextView>
            <TextView>Currently out of town</TextView>
          </InfoRow>
        </LinearLayout>
      </CardView>
    </RecyclerView>
    
    <!-- Quick Actions Section -->
    <CardView backgroundColor="lightYellow">
      <LinearLayout>
        <TextView style="subtitle">Need More Donors?</TextView>
        
        <Button 
          style="outlined"
          icon="refresh">
          Expand Search Radius to 20 km
        </Button>
        
        <Button 
          style="outlined"
          icon="campaign">
          Send Urgent Broadcast
        </Button>
        
        <Button 
          style="outlined"
          icon="contact_phone">
          Contact Blood Bank Network
        </Button>
      </LinearLayout>
    </CardView>
    
    <!-- Request Actions -->
    <LinearLayout orientation="horizontal" padding="16dp">
      <Button 
        style="outlined"
        flex="1"
        color="orange">
        Edit Request
      </Button>
      
      <Button 
        style="outlined"
        flex="1"
        color="gray">
        Cancel Request
      </Button>
      
      <Button 
        style="filled"
        flex="1"
        color="green">
        Mark as Fulfilled
      </Button>
    </LinearLayout>
    
  </NestedScrollView>
  
  <!-- Floating Action Button -->
  <FloatingActionButton 
    icon="add"
    text="Add Donor Manually"/>
    
</CoordinatorLayout>
```

### Backend Implementation:
```kotlin
class HospitalRequestTrackingViewModel : ViewModel() {
    
    private val _requestDetails = MutableLiveData<EmergencyRequest>()
    val requestDetails: LiveData<EmergencyRequest> = _requestDetails
    
    private val _donorResponses = MutableLiveData<List<DonorResponse>>()
    val donorResponses: LiveData<List<DonorResponse>> = _donorResponses
    
    private val _donorLocations = MutableLiveData<Map<String, GeoPoint>>()
    val donorLocations: LiveData<Map<String, GeoPoint>> = _donorLocations
    
    private val _statistics = MutableLiveData<ResponseStatistics>()
    val statistics: LiveData<ResponseStatistics> = _statistics
    
    private val _activityTimeline = MutableLiveData<List<TimelineEvent>>()
    val activityTimeline: LiveData<List<TimelineEvent>> = _activityTimeline
    
    init {
        setupRealtimeListeners()
    }
    
    fun loadRequestTracking(requestId: String) {
        // Real-time listener for request updates
        firestore.collection("emergency_requests")
            .document(requestId)
            .addSnapshotListener { snapshot, error ->
                if (error != null) {
                    Log.e("RequestTracking", "Error listening to request", error)
                    return@addSnapshotListener
                }
                
                snapshot?.let { doc ->
                    val request = doc.toObject<EmergencyRequest>()
                    _requestDetails.value = request
                    
                    // Load donor responses
                    loadDonorResponses(requestId)
                    
                    // Load activity timeline
                    loadActivityTimeline(requestId)
                    
                    // Calculate statistics
                    calculateStatistics(requestId)
                }
            }
    }
    
    fun loadDonorResponses(requestId: String) {
        // Real-time listener for all responses
        firestore.collection("request_responses")
            .whereEqualTo("requestId", requestId)
            .addSnapshotListener { snapshots, error ->
                if (error != null) return@addSnapshotListener
                
                val responses = mutableListOf<DonorResponse>()
                
                snapshots?.documents?.forEach { doc ->
                    val response = doc.toObject<RequestResponse>()
                    response?.let {
                        // Get donor details
                        firestore.collection("users")
                            .document(it.donorId)
                            .get()
                            .addOnSuccessListener { donorDoc ->
                                val donorProfile = donorDoc.toObject<DonorProfile>()
                                
                                responses.add(
                                    DonorResponse(
                                        response = it,
                                        donorProfile = donorProfile!!
                                    )
                                )
                                
                                _donorResponses.value = responses.sortedByDescending { r -> 
                                    r.response.timestamp 
                                }
                            }
                    }
                }
            }
        
        // Also load notified donors who haven't responded
        val request = _requestDetails.value
        request?.let {
            it.notifiedDonors.forEach { donorId ->
                // Check if donor has responded
                firestore.collection("request_responses")
                    .whereEqualTo("requestId", requestId)
                    .whereEqualTo("donorId", donorId)
                    .get()
                    .addOnSuccessListener { docs ->
                        if (docs.isEmpty) {
                            // Donor hasn't responded, add as pending
                            loadPendingDonor(donorId)
                        }
                    }
            }
        }
    }
    
    fun loadDonorLiveLocations(requestId: String) {
        // Listen to real-time location updates for en-route donors
        firestore.collection("donor_locations")
            .whereEqualTo("requestId", requestId)
            .addSnapshotListener { snapshots, error ->
                if (error != null) return@addSnapshotListener
                
                val locations = mutableMapOf<String, GeoPoint>()
                
                snapshots?.documents?.forEach { doc ->
                    val donorId = doc.getString("donorId") ?: return@forEach
                    val latitude = doc.getDouble("latitude") ?: return@forEach
                    val longitude = doc.getDouble("longitude") ?: return@forEach
                    
                    locations[donorId] = GeoPoint(latitude, longitude)
                }
                
                _donorLocations.value = locations
            }
    }
    
    fun calculateStatistics(requestId: String) {
        firestore.collection("request_responses")
            .whereEqualTo("requestId", requestId)
            .get()
            .addOnSuccessListener { documents ->
                val responses = documents.toObjects<RequestResponse>()
                
                val notifiedCount = _requestDetails.value?.notifiedDonors?.size ?: 0
                val acceptedCount = responses.count { it.status == "accepted" || it.status == "en_route" }
                val enRouteCount = responses.count { it.status == "en_route" }
                val arrivedCount = responses.count { it.status == "arrived" }
                val declinedCount = responses.count { it.status == "declined" }
                val pendingCount = notifiedCount - responses.size
                
                // Calculate average response time
                val acceptedResponses = responses.filter { 
                    it.status == "accepted" || it.status == "en_route" 
                }
                val avgResponseTime = if (acceptedResponses.isNotEmpty()) {
                    val requestCreatedAt = _requestDetails.value?.createdAt?.toDate()?.time ?: 0L
                    val responseTimes = acceptedResponses.map { response ->
                        (response.timestamp.toDate().time - requestCreatedAt) / 60000.0 // minutes
                    }
                    responseTimes.average()
                } else 0.0
                
                _statistics.value = ResponseStatistics(
                    notifiedCount = notifiedCount,
                    acceptedCount = acceptedCount,
                    enRouteCount = enRouteCount,
                    arrivedCount = arrivedCount,
                    declinedCount = declinedCount,
                    pendingCount = pendingCount,
                    avgResponseTimeMinutes = avgResponseTime
                )
            }
    }
    
    fun loadActivityTimeline(requestId: String) {
        val timeline = mutableListOf<TimelineEvent>()
        
        // Request creation event
        _requestDetails.value?.let { request ->
            timeline.add(
                TimelineEvent(
                    type = "request_posted",
                    title = "Request Posted",
                    description = "Notified ${request.notifiedDonors.size} eligible donors within ${request.searchRadius} km",
                    timestamp = request.createdAt,
                    icon = "campaign",
                    color = "blue"
                )
            )
        }
        
        // Load all responses and add to timeline
        firestore.collection("request_responses")
            .whereEqualTo("requestId", requestId)
            .orderBy("timestamp", Query.Direction.ASCENDING)
            .get()
            .addOnSuccessListener { documents ->
                documents.forEach { doc ->
                    val response = doc.toObject<RequestResponse>()
                    
                    // Get donor name
                    firestore.collection("users")
                        .document(response.donorId)
                        .get()
                        .addOnSuccessListener { donorDoc ->
                            val donorName = donorDoc.getString("fullName") ?: "Donor"
                            
                            when (response.status) {
                                "accepted" -> {
                                    timeline.add(
                                        TimelineEvent(
                                            type = "donor_accepted",
                                            title = "Donor Accepted",
                                            description = "$donorName accepted the request",
                                            timestamp = response.timestamp,
                                            icon = "check_circle",
                                            color = "green"
                                        )
                                    )
                                }
                                "en_route" -> {
                                    timeline.add(
                                        TimelineEvent(
                                            type = "donor_en_route",
                                            title = "Donor En Route",
                                            description = "$donorName is on the way",
                                            timestamp = response.timestamp,
                                            icon = "navigation",
                                            color = "orange"
                                        )
                                    )
                                }
                                "arrived" -> {
                                    timeline.add(
                                        TimelineEvent(
                                            type = "donor_arrived",
                                            title = "Donor Arrived",
                                            description = "$donorName has arrived at hospital",
                                            timestamp = response.timestamp,
                                            icon = "location_on",
                                            color = "green"
                                        )
                                    )
                                }
                                "declined" -> {
                                    timeline.add(
                                        TimelineEvent(
                                            type = "donor_declined",
                                            title = "Donor Declined",
                                            description = "$donorName declined: ${response.declineReason ?: 'No reason provided'}",
                                            timestamp = response.timestamp,
                                            icon = "cancel",
                                            color = "gray"
                                        )
                                    )
                                }
                            }
                            
                            // Sort timeline by timestamp
                            _activityTimeline.value = timeline.sortedByDescending { it.timestamp }
                        }
                }
            }
    }
    
    fun confirmDonorArrival(requestId: String, donorId: String) {
        // Generate verification code
        val verificationCode = (100000..999999).random().toString()
        
        // Save verification code
        val codeData = hashMapOf(
            "code" to verificationCode,
            "requestId" to requestId,
            "donorId" to donorId,
            "hospitalId" to _requestDetails.value?.hospitalId,
            "bloodGroup" to _requestDetails.value?.bloodGroup,
            "status" to "active",
            "createdAt" to Timestamp.now(),
            "expiresAt" to Timestamp(Date(System.currentTimeMillis() + 3600000)) // 1 hour
        )
        
        firestore.collection("verification_codes")
            .add(codeData)
            .addOnSuccessListener {
                // Update response status
                firestore.collection("request_responses")
                    .whereEqualTo("requestId", requestId)
                    .whereEqualTo("donorId", donorId)
                    .get()
                    .addOnSuccessListener { docs ->
                        docs.firstOrNull()?.reference?.update(
                            "status", "arrived",
                            "arrivedAt", Timestamp.now(),
                            "verificationCode", verificationCode
                        )
                        
                        // Show verification code to hospital staff
                        showVerificationCodeDialog(verificationCode, donorId)
                        
                        // Send code to donor via SMS
                        sendVerificationCodeSMS(donorId, verificationCode)
                    }
            }
    }
    
    fun expandSearchRadius(requestId: String, newRadius: Int) {
        // Update request search radius
        firestore.collection("emergency_requests")
            .document(requestId)
            .update("searchRadius", newRadius)
            .addOnSuccessListener {
                // Find additional donors
                findAdditionalDonors(requestId, newRadius)
            }
    }
    
    fun findAdditionalDonors(requestId: String, radius: Int) {
        val request = _requestDetails.value ?: return
        val hospitalLocation = request.hospitalLocation
        val bloodGroup = request.bloodGroup
        val alreadyNotified = request.notifiedDonors
        
        // Query for additional eligible donors
        firestore.collection("users")
            .whereEqualTo("role", "donor")
            .whereEqualTo("bloodGroup", bloodGroup)
            .whereEqualTo("isAvailable", true)
            .get()
            .addOnSuccessListener { documents ->
                val newDonors = documents.toObjects<DonorProfile>()
                    .filter { donor ->
                        val distance = calculateDistance(hospitalLocation, donor.location)
                        val isEligible = checkDonorEligibility(donor)
                        val notAlreadyNotified = !alreadyNotified.contains(donor.userId)
                        
                        distance <= radius && isEligible && notAlreadyNotified
                    }
                
                // Send notifications to new donors
                newDonors.forEach { donor ->
                    sendEmergencyNotification(donor, request, requestId)
                }
                
                // Update request with new notified donors
                val newNotifiedDonors = alreadyNotified + newDonors.map { it.userId }
                firestore.collection("emergency_requests")
                    .document(requestId)
                    .update(
                        "notifiedDonors", newNotifiedDonors,
                        "notifiedDonorsCount", newNotifiedDonors.size
                    )
                
                showMessage("${newDonors.size} additional donors notified")
            }
    }
    
    fun sendDirectRequest(requestId: String, donorId: String) {
        val request = _requestDetails.value ?: return
        
        // Get donor FCM token
        firestore.collection("users")
            .document(donorId)
            .get()
            .addOnSuccessListener { donorDoc ->
                val fcmToken = donorDoc.getString("fcmToken") ?: return@addOnSuccessListener
                
                // Send high-priority notification
                val notificationData = hashMapOf(
                    "title" to "🚨 URGENT: Direct Blood Request",
                    "body" to "${request.hospitalName} urgently needs ${request.bloodGroup} blood",
                    "type" to "direct_request",
                    "requestId" to requestId,
                    "priority" to "high",
                    "sound" to "emergency_alert"
                )
                
                sendPushNotification(fcmToken, notificationData)
                
                // Also send SMS
                sendDirectRequestSMS(donorDoc.getString("phone"), request)
            }
    }
    
    fun markRequestAsFulfilled(requestId: String, totalUnitsCollected: Int) {
        // Update request status
        firestore.collection("emergency_requests")
            .document(requestId)
            .update(
                "status", "fulfilled",
                "fulfilledAt", Timestamp.now(),
                "totalUnitsCollected", totalUnitsCollected
            )
            .addOnSuccessListener {
                // Notify all accepted donors
                notifyDonorsOfFulfillment(requestId)
                
                // Log completion
                logRequestCompletion(requestId)
                
                // Navigate back to dashboard
                navigateBackWithResult("fulfilled")
            }
    }
    
    fun cancelRequest(requestId: String, reason: String) {
        AlertDialog.Builder(context)
            .setTitle("Cancel Emergency Request")
            .setMessage("Are you sure you want to cancel this request? All notified donors will be informed.")
            .setPositiveButton("Yes, Cancel") { _, _ ->
                firestore.collection("emergency_requests")
                    .document(requestId)
                    .update(
                        "status", "cancelled",
                        "cancelledAt", Timestamp.now(),
                        "cancellationReason", reason
                    )
                    .addOnSuccessListener {
                        // Notify all donors
                        notifyDonorsOfCancellation(requestId, reason)
                        
                        navigateBackWithResult("cancelled")
                    }
            }
            .setNegativeButton("No", null)
            .show()
    }
    
    fun setupRealtimeListeners() {
        // This will be called in init to set up all real-time updates
    }
}

data class DonorResponse(
    val response: RequestResponse,
    val donorProfile: DonorProfile,
    val currentLocation: GeoPoint? = null,
    val estimatedArrival: Date? = null
)

data class ResponseStatistics(
    val notifiedCount: Int,
    val acceptedCount: Int,
    val enRouteCount: Int,
    val arrivedCount: Int,
    val declinedCount: Int,
    val pendingCount: Int,
    val avgResponseTimeMinutes: Double
)

data class TimelineEvent(
    val type: String,
    val title: String,
    val description: String,
    val timestamp: Timestamp,
    val icon: String,
    val color: String
)
```

### Features:
- **Real-time Updates**: Auto-refresh every 5 seconds for donor locations
- **Live Tracking**: Map shows all en-route donors with ETA
- **Push Actions**: Call, SMS, track donors directly
- **Statistics Dashboard**: Visual representation of response metrics
- **Activity Timeline**: Chronological event log
- **Smart Notifications**: Auto-notify additional donors if needed
- **Verification System**: Generate codes for donation confirmation

---

## SCREEN 14: DONOR PROFILE SCREEN
**File Name:** `DonorProfileActivity.kt`

**Purpose:** Complete donor profile management and viewing

### UI Components:
```xml
<CoordinatorLayout>
  <!-- Header with Background -->
  <AppBarLayout>
    <CollapsingToolbarLayout
      contentScrim="@color/primary"
      expandedTitleMarginStart="16dp">
      
      <!-- Cover Photo -->
      <ImageView 
        src="cover_photo"
        height="200dp"
        scaleType="centerCrop"/>
      
      <Toolbar>
        <IconButton id="back"/>
        <IconButton id="edit" visibility="conditional"/>
        <IconButton id="menu"/>
      </Toolbar>
    </CollapsingToolbarLayout>
  </AppBarLayout>
  
  <NestedScrollView>
    <!-- Profile Header -->
    <LinearLayout>
      <!-- Profile Photo -->
      <RelativeLayout>
        <CircleImageView 
          src="profile_photo"
          size="120dp"
          borderColor="white"
          borderWidth="4dp"
          marginTop="-60dp"/>
        
        <Badge 
          position="bottom_right"
          color="green"
          icon="check_circle"
          tooltip="Verified Donor"/>
      </RelativeLayout>
      
      <!-- Basic Info -->
      <TextView style="h2">Rajesh Kumar</TextView>
      <TextView style="caption" color="gray">@rajesh_kumar_123</TextView>
      
      <!-- Blood Group Badge -->
      <Chip 
        backgroundColor="red"
        textColor="white"
        size="large">
        <Icon>blood_drop</Icon>
        <TextView style="bold">O-</TextView>
      </Chip>
      
      <!-- Verification Status -->
      <LinearLayout 
        orientation="horizontal"
        marginTop="8dp">
        <Chip color="green">
          <Icon>verified</Icon>
          <TextView>Verified Donor</TextView>
        </Chip>
        
        <Chip color="blue">
          <Icon>star</Icon>
          <TextView>Top Contributor</TextView>
        </Chip>
      </LinearLayout>
    </LinearLayout>
    
    <!-- Statistics Cards -->
    <LinearLayout 
      orientation="horizontal"
      style="stats_container">
      
      <StatCard flex="1">
        <Icon>favorite</Icon>
        <TextView style="h1">15</TextView>
        <TextView style="caption">Lives Saved</TextView>
      </StatCard>
      
      <StatCard flex="1">
        <Icon>star</Icon>
        <TextView style="h1">4.9</TextView>
        <TextView style="caption">Rating</TextView>
      </StatCard>
      
      <StatCard flex="1">
        <Icon>emoji_events</Icon>
        <TextView style="h1">8</TextView>
        <TextView style="caption">Badges</TextView>
      </StatCard>
    </LinearLayout>
    
    <!-- Availability Status -->
    <CardView>
      <LinearLayout>
        <TextView style="subtitle">Availability Status</TextView>
        
        <LinearLayout 
          backgroundColor="lightGreen"
          padding="12dp"
          cornerRadius="8dp">
          <Icon color="green" size="large">check_circle</Icon>
          <LinearLayout flex="1">
            <TextView style="bold" color="green">Available for Donation</TextView>
            <TextView>Ready to donate within 10 km radius</TextView>
          </LinearLayout>
          <SwitchCompat 
            id="availabilityToggle"
            checked="true"
            visibility="conditional"/>
        </LinearLayout>
        
        <!-- Next Eligibility -->
        <Divider marginTop="12dp"/>
        
        <InfoRow>
          <Icon>calendar</Icon>
          <TextView>Last Donation:</TextView>
          <TextView style="bold">Nov 15, 2023</TextView>
        </InfoRow>
        
        <InfoRow>
          <Icon>event_available</Icon>
          <TextView>Next Eligible:</TextView>
          <TextView style="bold" color="green">Eligible Now!</TextView>
        </InfoRow>
        
        <!-- Progress Bar -->
        <TextView style="caption" marginTop="8dp">
          Days since last donation
        </TextView>
        <ProgressBar 
          style="horizontal"
          progress="125"
          max="90"
          progressColor="green"/>
        <TextView align="right">125 days</TextView>
      </LinearLayout>
    </CardView>
    
    <!-- Personal Information -->
    <CardView>
      <LinearLayout>
        <TextView style="subtitle">Personal Information</TextView>
        
        <InfoRow>
          <Icon>person</Icon>
          <TextView>Full Name:</TextView>
          <TextView>Rajesh Kumar</TextView>
        </InfoRow>
        
        <InfoRow>
          <Icon>cake</Icon>
          <TextView>Age:</TextView>
          <TextView>32 years</TextView>
        </InfoRow>
        
        <InfoRow>
          <Icon>wc</Icon>
          <TextView>Gender:</TextView>
          <TextView>Male</TextView>
        </InfoRow>
        
        <InfoRow>
          <Icon>fitness_center</Icon>
          <TextView>Weight:</TextView>
          <TextView>72 kg</TextView>
        </InfoRow>
        
        <InfoRow>
          <Icon>blood_drop</Icon>
          <TextView>Blood Group:</TextView>
          <TextView style="bold" color="red">O-</TextView>
        </InfoRow>
      </LinearLayout>
    </CardView>
    
    <!-- Contact Information -->
    <CardView>
      <LinearLayout>
        <TextView style="subtitle">Contact Information</TextView>
        
        <InfoRow>
          <Icon>phone</Icon>
          <TextView>Phone:</TextView>
          <TextView>+91-98765-43210</TextView>
          <IconButton id="callDonor" visibility="conditional">call</IconButton>
        </InfoRow>
        
        <InfoRow>
          <Icon>email</Icon>
          <TextView>Email:</TextView>
          <TextView>rajesh.kumar@email.com</TextView>
        </InfoRow>
        
        <InfoRow>
          <Icon>location_on</Icon>
          <TextView>Location:</TextView>
          <TextView>Bangalore, Karnataka</TextView>
        </InfoRow>
        
        <InfoRow>
          <Icon>home</Icon>
          <TextView>Address:</TextView>
          <TextView multiline="true">
            123, MG Road, Sector 5
            Bangalore - 560001
          </TextView>
        </InfoRow>
      </LinearLayout>
    </CardView>
    
    <!-- Donation Preferences -->
    <CardView>
      <LinearLayout>
        <TextView style="subtitle">Donation Preferences</TextView>
        
        <InfoRow>
          <Icon>location_searching</Icon>
          <TextView>Availability Radius:</TextView>
          <TextView style="bold">10 km</TextView>
        </InfoRow>
        
        <Slider 
          min="1"
          max="50"
          value="10"
          enabled="false"
          visibility="conditional"/>
        
        <InfoRow>
          <Icon>notifications</Icon>
          <TextView>Emergency Alerts:</TextView>
          <TextView color="green">Enabled</TextView>
        </InfoRow>
        
        <InfoRow>
          <Icon>schedule</Icon>
          <TextView>Preferred Time:</TextView>
          <TextView>Anytime</TextView>
        </InfoRow>
      </LinearLayout>
    </CardView>
    
    <!-- Medical Information -->
    <CardView>
      <LinearLayout>
        <TextView style="subtitle">Medical Information</TextView>
        
        <InfoRow>
          <Icon>health_and_safety</Icon>
          <TextView>Medical Conditions:</TextView>
          <TextView>None</TextView>
        </InfoRow>
        
        <InfoRow>
          <Icon>medication</Icon>
          <TextView>Current Medications:</TextView>
          <TextView>None</TextView>
        </InfoRow>
        
        <InfoRow>
          <Icon>vaccines</Icon>
          <TextView>Recent Vaccinations:</TextView>
          <TextView>COVID-19 (Booster - Jan 2024)</TextView>
        </InfoRow>
      </LinearLayout>
    </CardView>
    
    <!-- Badges & Achievements -->
    <CardView>
      <LinearLayout>
        <TextView style="subtitle">Badges & Achievements</TextView>
        
        <GridLayout columns="4">
          <BadgeItem>
            <ImageView src="badge_first_donation"/>
            <TextView style="caption">First Donation</TextView>
          </BadgeItem>
          
          <BadgeItem>
            <ImageView src="badge_5_donations"/>
            <TextView style="caption">5 Donations</TextView>
          </BadgeItem>
          
          <BadgeItem>
            <ImageView src="badge_10_donations"/>
            <TextView style="caption">10 Donations</TextView>
          </BadgeItem>
          
          <BadgeItem>
            <ImageView src="badge_warrior"/>
            <TextView style="caption">Warrior</TextView>
          </BadgeItem>
          
          <BadgeItem>
            <ImageView src="badge_quick_responder"/>
            <TextView style="caption">Quick Responder</TextView>
          </BadgeItem>
          
          <BadgeItem>
            <ImageView src="badge_rare_blood"/>
            <TextView style="caption">Rare Blood Hero</TextView>
          </BadgeItem>
          
          <BadgeItem>
            <ImageView src="badge_champion"/>
            <TextView style="caption">Champion</TextView>
          </BadgeItem>
          
          <BadgeItem opacity="0.3">
            <ImageView src="badge_hero_locked"/>
            <TextView style="caption">Hero (Locked)</TextView>
          </BadgeItem>
        </GridLayout>
      </LinearLayout>
    </CardView>
    
    <!-- Donation History -->
    <CardView>
      <LinearLayout>
        <LinearLayout orientation="horizontal">
          <TextView style="subtitle" flex="1">Donation History</TextView>
          <Button 
            style="text"
            id="viewAllHistory">
            View All
          </Button>
        </LinearLayout>
        
        <RecyclerView 
          id="donationHistoryList"
          maxHeight="300dp">
          
          <DonationHistoryItem>
            <LinearLayout orientation="horizontal">
              <CircleImageView 
                src="hospital_logo"
                size="48dp"/>
              
              <LinearLayout flex="1">
                <TextView style="bold">City Government Hospital</TextView>
                <TextView style="caption">Emergency Ward</TextView>
                <TextView style="caption">Nov 15, 2023</TextView>
              </LinearLayout>
              
              <LinearLayout align="right">
                <Chip color="green">
                  <Icon>check_circle</Icon>
                  <TextView>Completed</TextView>
                </Chip>
                <TextView style="caption">1 unit</TextView>
              </LinearLayout>
            </LinearLayout>
          </DonationHistoryItem>
          
          <DonationHistoryItem>
            <LinearLayout orientation="horizontal">
              <CircleImageView 
                src="hospital_logo"
                size="48dp"/>
              
              <LinearLayout flex="1">
                <TextView style="bold">Apollo Hospital</TextView>
                <TextView style="caption">Blood Bank</TextView>
                <TextView style="caption">Aug 10, 2023</TextView>
              </LinearLayout>
              
              <LinearLayout align="right">
                <Chip color="green">
                  <Icon>check_circle</Icon>
                  <TextView>Completed</TextView>
                </Chip>
                <TextView style="caption">1 unit</TextView>
              </LinearLayout>
            </LinearLayout>
          </DonationHistoryItem>
        </RecyclerView>
      </LinearLayout>
    </CardView>
    
    <!-- Reviews & Ratings -->
    <CardView>
      <LinearLayout>
        <LinearLayout orientation="horizontal">
          <TextView style="subtitle" flex="1">Reviews from Hospitals</TextView>
          <RatingBar 
            rating="4.9"
            size="small"/>
          <TextView>(15 reviews)</TextView>
        </LinearLayout>
        
        <RecyclerView 
          id="reviewsList"
          maxHeight="400dp">
          
          <ReviewItem>
            <LinearLayout>
              <LinearLayout orientation="horizontal">
                <CircleImageView src="hospital_logo" size="40dp"/>
                <LinearLayout flex="1">
                  <TextView style="bold">City Government Hospital</TextView>
                  <RatingBar rating="5.0" size="small"/>
                  <TextView style="caption">Nov 15, 2023</TextView>
                </LinearLayout>
              </LinearLayout>
              
              <TextView marginTop="8dp">
                "Excellent donor! Arrived promptly and was very cooperative. Highly recommended."
              </TextView>
              
              <LinearLayout orientation="horizontal" marginTop="8dp">
                <Chip size="small">Punctual</Chip>
                <Chip size="small">Professional</Chip>
                <Chip size="small">Cooperative</Chip>
              </LinearLayout>
            </LinearLayout>
          </ReviewItem>
          
          <ReviewItem>
            <LinearLayout>
              <LinearLayout orientation="horizontal">
                <CircleImageView src="hospital_logo" size="40dp"/>
                <LinearLayout flex="1">
                  <TextView style="bold">Apollo Hospital</TextView>
                  <RatingBar rating="5.0" size="small"/>
                  <TextView style="caption">Aug 10, 2023</TextView>
                </LinearLayout>
              </LinearLayout>
              
              <TextView marginTop="8dp">
                "Very reliable donor. Responded immediately to emergency request."
              </TextView>
            </LinearLayout>
          </ReviewItem>
        </RecyclerView>
      </LinearLayout>
    </CardView>
    
    <!-- Emergency Contact -->
    <CardView>
      <LinearLayout>
        <TextView style="subtitle">Emergency Contact</TextView>
        
        <InfoRow>
          <Icon>person</Icon>
          <TextView>Name:</TextView>
          <TextView>Priya Kumar (Spouse)</TextView>
        </InfoRow>
        
        <InfoRow>
          <Icon>phone</Icon>
          <TextView>Phone:</TextView>
          <TextView>+91-98765-43211</TextView>
        </InfoRow>
      </LinearLayout>
    </CardView>
    
    <!-- Account Information (visible only to owner) -->
    <CardView visibility="conditional">
      <LinearLayout>
        <TextView style="subtitle">Account Information</TextView>
        
        <InfoRow>
          <Icon>calendar_today</Icon>
          <TextView>Member Since:</TextView>
          <TextView>Jan 15, 2023</TextView>
        </InfoRow>
        
        <InfoRow>
          <Icon>verified_user</Icon>
          <TextView>Account Status:</TextView>
          <Chip color="green">Verified</Chip>
        </InfoRow>
        
        <InfoRow>
          <Icon>fingerprint</Icon>
          <TextView>User ID:</TextView>
          <TextView style="mono">JB-DonOR-2024-0123</TextView>
        </InfoRow>
      </LinearLayout>
    </CardView>
    
    <!-- Action Buttons (visible to hospital staff) -->
    <LinearLayout 
      orientation="horizontal"
      padding="16dp"
      visibility="conditional">
      
      <Button 
        style="outlined"
        flex="1"
        icon="phone">
        Call Donor
      </Button>
      
      <Button 
        style="filled"
        flex="1"
        icon="send">
        Send Request
      </Button>
    </LinearLayout>
    
  </NestedScrollView>
  
  <!-- Floating Action Button (visible only to owner) -->
  <FloatingActionButton 
    icon="edit"
    text="Edit Profile"
    visibility="conditional"/>
    
</CoordinatorLayout>
```

### Backend Implementation:
```kotlin
class DonorProfileViewModel : ViewModel() {
    
    private val _donorProfile = MutableLiveData<DonorProfile>()
    val donorProfile: LiveData<DonorProfile> = _donorProfile
    
    private val _donationHistory = MutableLiveData<List<Donation>>()
    val donationHistory: LiveData<List<Donation>> = _donationHistory
    
    private val _reviews = MutableLiveData<List<Review>>()
    val reviews: LiveData<List<Review>> = _reviews
    
    private val _badges = MutableLiveData<List<Badge>>()
    val badges: LiveData<List<Badge>> = _badges
    
    private val _statistics = MutableLiveData<DonorStatistics>()
    val statistics: LiveData<DonorStatistics> = _statistics
    
    fun loadDonorProfile(donorId: String) {
        firestore.collection("users")
            .document(donorId)
            .addSnapshotListener { snapshot, error ->
                if (error != null) return@addSnapshotListener
                
                snapshot?.let { doc ->
                    val profile = doc.toObject<DonorProfile>()
                    _donorProfile.value = profile
                    
                    // Load related data
                    loadDonationHistory(donorId)
                    loadReviews(donorId)
                    loadBadges(donorId)
                    calculateStatistics(donorId)
                }
            }
    }
    
    fun loadDonationHistory(donorId: String, limit: Int = 10) {
        firestore.collection("donations")
            .whereEqualTo("donorId", donorId)
            .whereEqualTo("status", "completed")
            .orderBy("donationDate", Query.Direction.DESCENDING)
            .limit(limit.toLong())
            .get()
            .addOnSuccessListener { documents ->
                val donations = documents.toObjects<Donation>()
                
                // Enrich with hospital details
                val enrichedDonations = donations.map { donation ->
                    firestore.collection("hospitals")
                        .document(donation.hospitalId)
                        .get()
                        .addOnSuccessListener { hospitalDoc ->
                            donation.hospitalName = hospitalDoc.getString("name") ?: ""
                            donation.hospitalLogo = hospitalDoc.getString("logoUrl") ?: ""
                        }
                    donation
                }
                
                _donationHistory.value = enrichedDonations
            }
    }
    
    fun loadReviews(donorId: String) {
        firestore.collection("donor_reviews")
            .whereEqualTo("donorId", donorId)
            .orderBy("reviewDate", Query.Direction.DESCENDING)
            .get()
            .addOnSuccessListener { documents ->
                val reviews = documents.toObjects<Review>()
                _reviews.value = reviews
            }
    }
    
    fun loadBadges(donorId: String) {
        firestore.collection("users")
            .document(donorId)
            .get()
            .addOnSuccessListener { doc ->
                val badgeIds = doc.get("badges") as? List<String> ?: emptyList()
                
                // Get badge details
                firestore.collection("badges")
                    .whereIn(FieldPath.documentId(), badgeIds.ifEmpty { listOf("dummy") })
                    .get()
                    .addOnSuccessListener { badgeDocs ->
                        val badges = badgeDocs.toObjects<Badge>()
                        _badges.value = badges
                    }
            }
    }
    
    fun calculateStatistics(donorId: String) {
        // Get donation count
        firestore.collection("donations")
            .whereEqualTo("donorId", donorId)
            .whereEqualTo("status", "completed")
            .get()
            .addOnSuccessListener { donations ->
                val totalDonations = donations.size()
                val totalUnits = donations.sumOf { 
                    it.getLong("unitsDonated")?.toInt() ?: 0 
                }
                
                // Get average rating
                firestore.collection("donor_reviews")
                    .whereEqualTo("donorId", donorId)
                    .get()
                    .addOnSuccessListener { reviews ->
                        val avgRating = if (reviews.isEmpty) 0.0 else {
                            reviews.mapNotNull { 
                                it.getDouble("rating") 
                            }.average()
                        }
                        
                        // Get average response time
                        calculateAverageResponseTime(donorId) { avgResponseTime ->
                            _statistics.value = DonorStatistics(
                                totalDonations = totalDonations,
                                totalUnits = totalUnits,
                                livesSaved = totalUnits * 3, // Estimate
                                averageRating = avgRating.toFloat(),
                                totalReviews = reviews.size(),
                                averageResponseTimeMinutes = avgResponseTime,
                                badges = _badges.value?.size ?: 0
                            )
                        }
                    }
            }
    }
    
    fun calculateAverageResponseTime(
        donorId: String, 
        callback: (Double) -> Unit
    ) {
        firestore.collection("request_responses")
            .whereEqualTo("donorId", donorId)
            .whereEqualTo("status", "accepted")
            .get()
            .addOnSuccessListener { responses ->
                if (responses.isEmpty) {
                    callback(0.0)
                    return@addOnSuccessListener
                }
                
                val responseTimes = mutableListOf<Double>()
                
                responses.forEach { responseDoc ->
                    val requestId = responseDoc.getString("requestId") ?: return@forEach
                    val responseTime = responseDoc.getTimestamp("timestamp") ?: return@forEach
                    
                    // Get request creation time
                    firestore.collection("emergency_requests")
                        .document(requestId)
                        .get()
                        .addOnSuccessListener { requestDoc ->
                            val requestTime = requestDoc.getTimestamp("createdAt") ?: return@addOnSuccessListener
                            
                            val timeDiff = (responseTime.toDate().time - requestTime.toDate().time) / 60000.0
                            responseTimes.add(timeDiff)
                            
                            if (responseTimes.size == responses.size()) {
                                callback(responseTimes.average())
                            }
                        }
                }
            }
    }
    
    fun updateAvailability(isAvailable: Boolean) {
        val userId = FirebaseAuth.getInstance().currentUser?.uid ?: return
        
        firestore.collection("users")
            .document(userId)
            .update("isAvailable", isAvailable)
            .addOnSuccessListener {
                showMessage(if (isAvailable) "You are now available for donations" else "Availability status updated")
            }
    }
    
    fun updateAvailabilityRadius(radius: Int) {
        val userId = FirebaseAuth.getInstance().currentUser?.uid ?: return
        
        firestore.collection("users")
            .document(userId)
            .update("availabilityRadius", radius)
            .addOnSuccessListener {
                showMessage("Availability radius updated to $radius km")
            }
    }
}

data class DonorStatistics(
    val totalDonations: Int,
    val totalUnits: Int,
    val livesSaved: Int,
    val averageRating: Float,
    val totalReviews: Int,
    val averageResponseTimeMinutes: Double,
    val badges: Int
)

data class Review(
    val id: String = "",
    val donorId: String = "",
    val hospitalId: String = "",
    val hospitalName: String = "",
    val hospitalLogo: String = "",
    val requestId: String = "",
    val rating: Float = 0f,
    val reviewText: String = "",
    val tags: List<String> = emptyList(),
    val reviewDate: Timestamp = Timestamp.now(),
    val reviewedBy: String = ""
)

data class Badge(
    val id: String = "",
    val name: String = "",
    val description: String = "",
    val iconUrl: String = "",
    val category: String = "", // milestone, achievement, special
    val requirement: String = "",
    val unlockedAt: Timestamp? = null
)
```

---

## SCREEN 15: HOSPITAL STAFF PROFILE SCREEN
**File Name:** `HospitalProfileActivity.kt`

**Purpose:** Hospital staff profile with hospital information

### UI Components:
```xml
<CoordinatorLayout>
  <!-- Similar structure to Donor Profile but with hospital-specific content -->
  
  <AppBarLayout>
    <CollapsingToolbarLayout>
      <ImageView src="hospital_cover_photo"/>
      <Toolbar>
        <IconButton id="back"/>
        <IconButton id="edit"/>
        <IconButton id="menu"/>
      </Toolbar>
    </CollapsingToolbarLayout>
  </AppBarLayout>
  
  <NestedScrollView>
    <!-- Staff Profile -->
    <LinearLayout>
      <CircleImageView src="staff_photo" size="120dp"/>
      <TextView style="h2">Dr. Rajesh Kumar</TextView>
      <TextView style="caption">Blood Bank In-Charge</TextView>
      
      <Chip>
        <Icon>verified</Icon>
        <TextView>Verified Hospital Staff</TextView>
      </Chip>
    </LinearLayout>
    
    <!-- Hospital Information -->
    <CardView>
      <LinearLayout>
        <TextView style="subtitle">Hospital Information</TextView>
        
        <LinearLayout orientation="horizontal">
          <ImageView src="hospital_logo" size="60dp"/>
          <LinearLayout flex="1">
            <TextView style="h3">City Government Hospital</TextView>
            <RatingBar rating="4.7" size="small"/>
            <TextView style="caption">Government Hospital</TextView>
          </LinearLayout>
        </LinearLayout>
        
        <InfoRow>
          <Icon>location_on</Icon>
          <TextView>Address:</TextView>
          <TextView multiline="true">
            123, MG Road, Sector 5
            Bangalore - 560001
          </TextView>
        </InfoRow>
        
        <InfoRow>
          <Icon>phone</Icon>
          <TextView>Hospital Phone:</TextView>
          <TextView>+91-80-12345678</TextView>
        </InfoRow>
        
        <InfoRow>
          <Icon>emergency</Icon>
          <TextView>Emergency Contact:</TextView>
          <TextView>+91-80-12345679</TextView>
        </InfoRow>
        
        <InfoRow>
          <Icon>local_hospital</Icon>
          <TextView>Blood Bank Phone:</TextView>
          <TextView>+91-80-12345680</TextView>
        </InfoRow>
      </LinearLayout>
    </CardView>
    
    <!-- Staff Details -->
    <CardView>
      <LinearLayout>
        <TextView style="subtitle">Staff Details</TextView>
        
        <InfoRow>
          <Icon>badge</Icon>
          <TextView>Staff ID:</TextView>
          <TextView>CGSH-BB-2024-001</TextView>
        </InfoRow>
        
        <InfoRow>
          <Icon>work</Icon>
          <TextView>Designation:</TextView>
          <TextView>Blood Bank In-Charge</TextView>
        </InfoRow>
        
        <InfoRow>
          <Icon>department</Icon>
          <TextView>Department:</TextView>
          <TextView>Blood Bank & Transfusion</TextView>
        </InfoRow>
        
        <InfoRow>
          <Icon>email</Icon>
          <TextView>Email:</TextView>
          <TextView>rajesh.kumar@cityhospital.org</TextView>
        </InfoRow>
        
        <InfoRow>
          <Icon>phone</Icon>
          <TextView>Direct Phone:</TextView>
          <TextView>+91-98765-43210</TextView>
        </InfoRow>
      </LinearLayout>
    </CardView>
    
    <!-- Activity Statistics -->
    <LinearLayout orientation="horizontal">
      <StatCard>
        <TextView style="h1">45</TextView>
        <TextView style="caption">Requests Posted</TextView>
      </StatCard>
      
      <StatCard>
        <TextView style="h1">120</TextView>
        <TextView style="caption">Donations Facilitated</TextView>
      </StatCard>
      
      <StatCard>
        <TextView style="h1">98%</TextView>
        <TextView style="caption">Success Rate</TextView>
      </StatCard>
    </LinearLayout>
    
    <!-- Available Blood Groups -->
    <CardView>
      <LinearLayout>
        <TextView style="subtitle">Blood Groups Available</TextView>
        
        <ChipGroup>
          <Chip>A+</Chip>
          <Chip>A-</Chip>
          <Chip>B+</Chip>
          <Chip>B-</Chip>
          <Chip>O+</Chip>
          <Chip>O-</Chip>
          <Chip>AB+</Chip>
          <Chip>AB-</Chip>
        </ChipGroup>
      </LinearLayout>
    </CardView>
    
    <!-- Recent Requests -->
    <CardView>
      <LinearLayout>
        <TextView style="subtitle">Recent Requests</TextView>
        
        <RecyclerView id="recentRequestsList">
          <!-- Request items -->
        </RecyclerView>
      </LinearLayout>
    </CardView>
    
    <!-- Reviews from Donors -->
    <CardView>
      <LinearLayout>
        <TextView style="subtitle">Reviews from Donors</TextView>
        <RatingBar rating="4.7"/>
        
        <RecyclerView id="hospitalReviewsList">
          <!-- Review items -->
        </RecyclerView>
      </LinearLayout>
    </CardView>
    
    <!-- Verification Documents (visible to admin only) -->
    <CardView visibility="admin_only">
      <LinearLayout>
        <TextView style="subtitle">Verification Documents</TextView>
        
        <ImageView src="staff_id_card"/>
        <ImageView src="hospital_license"/>
        <ImageView src="authorization_letter"/>
      </LinearLayout>
    </CardView>
    
  </NestedScrollView>
  
</CoordinatorLayout>
```

---

## SCREEN 16: NOTIFICATIONS SCREEN
**File Name:** `NotificationsActivity.kt`

**Purpose:** Centralized notification center

### UI Components:
```xml
<LinearLayout orientation="vertical">
  <!-- Toolbar -->
  <Toolbar>
    <IconButton id="back"/>
    <TextView>Notifications</TextView>
    <IconButton id="markAllRead"/>
    <IconButton id="settings"/>
  </Toolbar>
  
  <!-- Filter Tabs -->
  <TabLayout>
    <Tab>All</Tab>
    <Tab>Emergency</Tab>
    <Tab>Requests</Tab>
    <Tab>Updates</Tab>
    <Tab>Achievements</Tab>
  </TabLayout>
  
  <!-- Notifications List -->
  <RecyclerView id="notificationsList">
    
    <!-- Emergency Request Notification -->
    <CardView 
      backgroundColor="lightRed"
      elevation="4dp">
      <LinearLayout>
        <Badge color="red" animation="pulse">URGENT</Badge>
        
        <LinearLayout orientation="horizontal">
          <Icon 
            color="red" 
            size="large"
            animation="pulse">
            emergency
          </Icon>
          
          <LinearLayout flex="1">
            <TextView style="bold">Emergency Blood Request</TextView>
            <TextView>
              City Hospital needs O- blood (2 units)
            </TextView>
            <TextView style="caption" color="gray">
              2.3 km away • 2 minutes ago
            </TextView>
          </LinearLayout>
        </LinearLayout>
        
        <LinearLayout orientation="horizontal" marginTop="8dp">
          <Button style="outlined">Decline</Button>
          <Button style="filled" color="red">Accept</Button>
        </LinearLayout>
      </LinearLayout>
    </CardView>
    
    <!-- Donor Acceptance Notification (for hospital) -->
    <CardView>
      <LinearLayout>
        <LinearLayout orientation="horizontal">
          <Icon color="green" size="large">check_circle</Icon>
          
          <LinearLayout flex="1">
            <TextView style="bold">Donor Accepted Request</TextView>
            <TextView>
              Rajesh Kumar accepted your emergency request
            </TextView>
            <TextView style="caption" color="gray">
              Request #ER-2024-001 • 5 minutes ago
            </TextView>
          </LinearLayout>
        </LinearLayout>
        
        <Button style="outlined" icon="visibility">View Details</Button>
      </LinearLayout>
    </CardView>
    
    <!-- Donation Completed Notification -->
    <CardView>
      <LinearLayout>
        <LinearLayout orientation="horizontal">
          <Icon color="green" size="large">favorite</Icon>
          
          <LinearLayout flex="1">
            <TextView style="bold">Donation Completed!</TextView>
            <TextView>
              Your donation at City Hospital was successful. Thank you for saving lives!
            </TextView>
            <TextView style="caption" color="gray">
              Today, 11:30 AM
            </TextView>
          </LinearLayout>
        </LinearLayout>
        
        <Chip color="green">+1 Life Saved</Chip>
      </LinearLayout>
    </CardView>
    
    <!-- Badge Unlocked Notification -->
    <CardView>
      <LinearLayout>
        <LinearLayout orientation="horizontal">
          <Icon color="gold" size="large">emoji_events</Icon>
          
          <LinearLayout flex="1">
            <TextView style="bold">New Badge Unlocked!</TextView>
            <TextView>
              Congratulations! You've earned the "Champion" badge for 10 donations.
            </TextView>
            <TextView style="caption" color="gray">
              Yesterday, 6:45 PM
            </TextView>
          </LinearLayout>
          
          <ImageView src="badge_champion" size="48dp"/>
        </LinearLayout>
        
        <Button style="text">View Badge</Button>
      </LinearLayout>
    </CardView>
    
    <!-- Request Fulfilled Notification -->
    <CardView>
      <LinearLayout>
        <LinearLayout orientation="horizontal">
          <Icon color="blue" size="large">check_circle</Icon>
          
          <LinearLayout flex="1">
            <TextView style="bold">Request Fulfilled</TextView>
            <TextView>
              Your emergency request #ER-2024-001 has been fulfilled. 3 donors responded.
            </TextView>
            <TextView style="caption" color="gray">
              Yesterday, 2:30 PM
            </TextView>
          </LinearLayout>
        </LinearLayout>
      </LinearLayout>
    </CardView>
    
    <!-- Eligibility Reminder -->
    <CardView>
      <LinearLayout>
        <LinearLayout orientation="horizontal">
          <Icon color="green" size="large">event_available</Icon>
          
          <LinearLayout flex="1">
            <TextView style="bold">You're Eligible to Donate!</TextView>
            <TextView>
              It's been 90 days since your last donation. You can donate again!
            </TextView>
            <TextView style="caption" color="gray">
              2 days ago
            </TextView>
          </LinearLayout>
        </LinearLayout>
        
        <Button style="outlined">Update Availability</Button>
      </LinearLayout>
    </CardView>
    
    <!-- System Update Notification -->
    <CardView>
      <LinearLayout>
        <LinearLayout orientation="horizontal">
          <Icon color="blue" size="large">info</Icon>
          
          <LinearLayout flex="1">
            <TextView style="bold">App Update Available</TextView>
            <TextView>
              Version 2.0 includes new features and performance improvements.
            </TextView>
            <TextView style="caption" color="gray">
              3 days ago
            </TextView>
          </LinearLayout>
        </LinearLayout>
        
        <Button style="filled">Update Now</Button>
      </LinearLayout>
    </CardView>
    
  </RecyclerView>
  
  <!-- Empty State -->
  <LinearLayout 
    id="emptyState"
    visibility="gone"
    gravity="center"
    flex="1">
    <LottieAnimationView src="empty_notifications"/>
    <TextView style="h3">No Notifications</TextView>
    <TextView style="caption" color="gray">
      You're all caught up!
    </TextView>
  </LinearLayout>
  
</LinearLayout>
```

### Backend Implementation:
```kotlin
class NotificationsViewModel : ViewModel() {
    
    private val _notifications = MutableLiveData<List<AppNotification>>()
    val notifications: LiveData<List<AppNotification>> = _notifications
    
    private val _unreadCount = MutableLiveData<Int>()
    val unreadCount: LiveData<Int> = _unreadCount
    
    init {
        loadNotifications()
        setupRealtimeListener()
    }
    
    fun loadNotifications(filter: String = "all") {
        val userId = FirebaseAuth.getInstance().currentUser?.uid ?: return
        
        var query = firestore.collection("notifications")
            .whereEqualTo("userId", userId)
            .orderBy("timestamp", Query.Direction.DESCENDING)
        
        if (filter != "all") {
            query = query.whereEqualTo("category", filter)
        }
        
        query.limit(50)
            .get()
            .addOnSuccessListener { documents ->
                val notifications = documents.toObjects<AppNotification>()
                _notifications.value = notifications
                
                // Count unread
                val unread = notifications.count { !it.isRead }
                _unreadCount.value = unread
            }
    }
    
    fun setupRealtimeListener() {
        val userId = FirebaseAuth.getInstance().currentUser?.uid ?: return
        
        firestore.collection("notifications")
            .whereEqualTo("userId", userId)
            .whereEqualTo("isRead", false)
            .addSnapshotListener { snapshots, error ->
                if (error != null) return@addSnapshotListener
                
                snapshots?.documentChanges?.forEach { change ->
                    if (change.type == DocumentChange.Type.ADDED) {
                        val notification = change.document.toObject<AppNotification>()
                        
                        // Show local notification
                        showLocalNotification(notification)
                        
                        // Update unread count
                        _unreadCount.value = (_unreadCount.value ?: 0) + 1
                    }
                }
            }
    }
    
    fun markAsRead(notificationId: String) {
        firestore.collection("notifications")
            .document(notificationId)
            .update("isRead", true)
            .addOnSuccessListener {
                _unreadCount.value = (_unreadCount.value ?: 0) - 1
            }
    }
    
    fun markAllAsRead() {
        val userId = FirebaseAuth.getInstance().currentUser?.uid ?: return
        
        firestore.collection("notifications")
            .whereEqualTo("userId", userId)
            .whereEqualTo("isRead", false)
            .get()
            .addOnSuccessListener { documents ->
                val batch = firestore.batch()
                
                documents.forEach { doc ->
                    batch.update(doc.reference, "isRead", true)
                }
                
                batch.commit().addOnSuccessListener {
                    _unreadCount.value = 0
                    loadNotifications()
                }
            }
    }
    
    fun deleteNotification(notificationId: String) {
        firestore.collection("notifications")
            .document(notificationId)
            .delete()
            .addOnSuccessListener {
                loadNotifications()
            }
    }
    
    fun showLocalNotification(notification: AppNotification) {
        val notificationManager = context.getSystemService(Context.NOTIFICATION_SERVICE) as NotificationManager
        
        // Create notification channel for Android O and above
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
            val channel = NotificationChannel(
                notification.category,
                notification.category.capitalize(),
                when (notification.priority) {
                    "high" -> NotificationManager.IMPORTANCE_HIGH
                    "urgent" -> NotificationManager.IMPORTANCE_HIGH
                    else -> NotificationManager.IMPORTANCE_DEFAULT
                }
            ).apply {
                description = "Jeeva-Bindu ${notification.category} notifications"
                enableVibration(true)
                if (notification.priority == "urgent") {
                    setSound(
                        Uri.parse("android.resource://${context.packageName}/raw/emergency_alert"),
                        AudioAttributes.Builder()
                            .setUsage(AudioAttributes.USAGE_NOTIFICATION)
                            .build()
                    )
                }
            }
            notificationManager.createNotificationChannel(channel)
        }
        
        // Build notification
        val builder = NotificationCompat.Builder(context, notification.category)
            .setSmallIcon(R.drawable.ic_notification)
            .setContentTitle(notification.title)
            .setContentText(notification.body)
            .setPriority(
                when (notification.priority) {
                    "high", "urgent" -> NotificationCompat.PRIORITY_HIGH
                    else -> NotificationCompat.PRIORITY_DEFAULT
                }
            )
            .setAutoCancel(true)
        
        // Add action buttons based on notification type
        when (notification.type) {
            "emergency_request" -> {
                val acceptIntent = Intent(context, AcceptRequestActivity::class.java).apply {
                    putExtra("requestId", notification.data["requestId"])
                }
                val acceptPendingIntent = PendingIntent.getActivity(
                    context, 0, acceptIntent, PendingIntent.FLAG_IMMUTABLE
                )
                
                builder.addAction(
                    R.drawable.ic_check,
                    "Accept",
                    acceptPendingIntent
                )
            }
        }
        
        // Show notification
        notificationManager.notify(notification.id.hashCode(), builder.build())
    }
}

data class AppNotification(
    val id: String = "",
    val userId: String = "",
    val type: String = "", // emergency_request, donor_response, donation_completed, etc.
    val category: String = "", // emergency, requests, updates, achievements
    val title: String = "",
    val body: String = "",
    val data: Map<String, String> = emptyMap(),
    val priority: String = "normal", // normal, high, urgent
    val isRead: Boolean = false,
    val timestamp: Timestamp = Timestamp.now(),
    val actionUrl: String = "",
    val iconUrl: String = ""
)
```

---

*I'll continue with Settings Screen, Admin Dashboard, and the complete backend architecture in the next part. Would you like me to proceed?*

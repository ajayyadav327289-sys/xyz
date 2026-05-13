# HYPHEN CABLES - User Guide

## 🚀 Getting Started

Welcome to the Hyphen Cables Enterprise Quotation Management System! This guide will help you navigate and use all features of the application.

---

## 📱 Application Layout

### Sidebar Navigation (Left)
- **Dashboard** - Overview and statistics
- **Quotations** - View and manage all quotations
- **Client Master** - Manage client database
- **Product Master** - Manage product catalog

### Top Header
- Search bar for quick access
- Notification bell
- User profile (Rajesh Singh - Admin)

---

## 1️⃣ DASHBOARD

### What You'll See:
- **6 Statistics Cards:**
  - Total Quotations
  - Draft Quotations
  - Sent Quotations
  - Approved Quotations
  - Rejected Quotations
  - Total Quoted Value

- **2 Charts:**
  - Monthly Quotation Value (Bar Chart)
  - Product Category Distribution (Pie Chart)

- **Recent Quotations Table:**
  - Last 5 quotations created

### Quick Actions:
- Click **"Create Quotation"** button (top right) to start a new quotation

---

## 2️⃣ CREATING A NEW QUOTATION

### Step 1: Click "Create Quotation"
From Dashboard or Quotations page, click the blue **"Create Quotation"** button.

### Step 2: Fill Quotation Details

**Basic Information:**
- Quotation Number is auto-generated (e.g., HCPL/QTN/2026-27/001)
- Select Quotation Date (defaults to today)
- Select Validity Date (defaults to 30 days from today)
- Enter Enquiry Reference Number (if applicable)
- Enter Enquiry Date (if applicable)
- Enter Tender/Project Name (required)
- Select Status (Draft, Under Review, Sent to Client, etc.)
- Select Template Type (Standard, Government Tender, etc.)

### Step 3: Select Client

**From Client Dropdown:**
1. Click the "Select Client" dropdown
2. Choose from existing clients (e.g., MSEDCL, Indian Railways, L&T, BHEL, Reliance)
3. Client details will auto-populate:
   - Contact Person
   - Mobile & Email
   - Address
   - GST Number

**Need to add a new client?**
- Go to Client Master → Add Client first, then return to create quotation

### Step 4: Add Product Line Items

**Option A: Load from Product Master**
1. Click the "Load Product" dropdown in the table
2. Select a pre-configured product
3. Product details will auto-fill:
   - Category, Description, Size
   - Standard, Unit, Rate, GST%

**Option B: Manual Entry**
1. Click "Add Item" button
2. Fill each field manually:
   - Select Category (LT XLPE Power Cable, Control Cable, etc.)
   - Enter Description
   - Enter Size (e.g., 3.5C x 95 sq.mm)
   - Select Standard (IS 7098 Part 1, etc.)
   - Select Unit (Meter, KM, Coil, etc.)
   - Enter Quantity
   - Enter Rate per unit
   - Enter GST % (default 18%)

**Item Actions:**
- **Add Item** (➕ button) - Add more rows
- **Duplicate Item** (➕ in row) - Copy a row
- **Delete Item** (🗑️ button) - Remove a row

**Automatic Calculations:**
- Basic Amount = Quantity × Rate
- GST Amount = Basic Amount × GST%
- Total = Basic Amount + GST Amount
- All calculations happen instantly!

### Step 5: Add Additional Charges (Optional)

In the Summary section, you can add:
- **Discount** (₹) - Will be subtracted
- **Freight** (₹) - Will be added
- **Packing & Forwarding** (₹) - Will be added

The Grand Total automatically adjusts, including:
- Round-off adjustment
- **Amount in Words** (displayed in Indian format)

### Step 6: Review Terms & Conditions

**Pre-loaded Terms:**
- 11 professional terms are already added
- Edit any term by clicking on it
- Delete terms using the 🗑️ button
- Add new terms using "Add Term" button

**Common Terms Included:**
- Price validity
- GST clause
- Delivery terms
- Payment terms
- Price variation clause
- Manufacturing standards

### Step 7: Add Internal Notes (Optional)

Use the Notes section for:
- Follow-up reminders
- Special instructions
- Management remarks
- Client preferences

### Step 8: Save Your Quotation

**Three Options:**

1. **Save Quotation** (Blue button)
   - Saves to database
   - Can edit later
   - Status remains as selected

2. **Save & Download PDF** (Green button)
   - Saves to database
   - Immediately downloads professional PDF
   - Ready to email to client

3. **Cancel** (Gray button)
   - Discards changes
   - Returns to Quotations list

---

## 3️⃣ MANAGING QUOTATIONS

### View All Quotations
- Click **"Quotations"** in sidebar
- See all quotations in table format

### Search Quotations
- Type in search bar:
  - Quotation number (e.g., HCPL/QTN/2026-27/001)
  - Client name (e.g., MSEDCL)
  - Project name

### Filter Quotations
- Use Status filter dropdown:
  - All
  - Draft
  - Under Review
  - Sent to Client
  - Revised
  - Approved
  - Rejected
  - Converted to Order

### Quotation Actions

**For each quotation, you can:**

1. **Download PDF** (📥 Download icon)
   - Generates professional A4 PDF
   - Includes all details
   - Ready for printing or emailing

2. **Edit Quotation** (✏️ Edit icon)
   - Modify any field
   - Add/remove items
   - Change status
   - Save changes or create revision

3. **Delete Quotation** (🗑️ Delete icon)
   - Removes quotation permanently
   - Confirmation required

### View Summary Statistics
At the bottom of Quotations page:
- Total Quotations
- Total Value
- Approved Value
- Pending Approval count

---

## 4️⃣ CLIENT MASTER

### View All Clients
- Click **"Client Master"** in sidebar
- See all clients in card view

### Add New Client

1. Click **"Add Client"** button (top right)
2. Fill in the form:
   - **Client Name** (required)
   - **Client Type** (DISCOM, Railway, PSU, etc.)
   - Department
   - Full Address
   - GST Number
   - State
   - **Contact Person** (required)
   - **Mobile** (required)
   - **Email** (required)
   - Payment Terms (e.g., "30 days credit")
   - Delivery Location

3. Click **"Save Client"**

### Edit Client
- Click ✏️ Edit icon on client card
- Modify details
- Click "Save Client"

### Delete Client
- Click 🗑️ Delete icon on client card
- Confirm deletion

### Search Clients
- Use search bar to find by:
  - Client name
  - Client type
  - Contact person

### Client Types Available:
1. DISCOM
2. Electricity Board
3. Railway
4. PSU
5. Government Department
6. EPC Contractor
7. Dealer
8. Distributor
9. Private Industry
10. Export Client

---

## 5️⃣ PRODUCT MASTER

### View All Products
- Click **"Product Master"** in sidebar
- See all products in table view

### Add New Product

1. Click **"Add Product"** button (top right)
2. Fill in the form:
   - **Product Category** (LT XLPE Power Cable, etc.)
   - **Description** (required)
   - **Size** (required) (e.g., 3.5C x 95 sq.mm)
   - Voltage Grade (e.g., 1.1 KV Grade)
   - Standard (IS 7098 Part 1, etc.)
   - Unit (Meter, KM, Coil, Drum, Nos.)
   - HSN Code (e.g., 85444900)
   - GST Rate (%) (default 18%)
   - Base Rate (₹)
   - Remarks

3. Click **"Save Product"**

### Edit Product
- Click ✏️ Edit icon in Actions column
- Modify details
- Click "Save Product"

### Delete Product
- Click 🗑️ Delete icon in Actions column
- Confirm deletion

### Search & Filter Products
- **Search bar:** Find by description, size, or category
- **Category filter:** Filter by specific product category

### Product Categories:
1. LT XLPE Power Cable
2. LT PVC Power Cable
3. Control Cable
4. Instrumentation Cable
5. AB Cable
6. ACSR Conductor
7. AAAC Conductor
8. Domestic Wire
9. House Wire
10. Submersible Cable
11. Custom Product

---

## 6️⃣ PDF QUOTATIONS

### What's Included in PDF:

**Header:**
- HYPHEN CABLES PRIVATE LIMITED
- Company tagline
- ISO/BIS certifications
- Email & Website

**Quotation Details:**
- Quotation Number & Revision
- Date & Validity
- Reference Number
- Project Name

**Client Details:**
- Client Name
- Address
- Contact Person
- Email

**Product Table:**
- All line items with:
  - Description, Size, Voltage, Standard
  - Quantity, Rate, Basic Amount
  - GST %, Total Amount

**Summary:**
- Subtotal
- Discount (if any)
- Total GST
- Freight (if any)
- Packing & Forwarding (if any)
- Round Off
- **Grand Total**
- **Amount in Words**

**Terms & Conditions:**
- All selected terms (numbered)

**Footer:**
- Authorized Signatory section
- Computer-generated note
- Page number

### Using the PDF:
- ✅ Print directly
- ✅ Email to clients
- ✅ Submit for tenders
- ✅ Attach to proposals
- ✅ Archive for records

---

## 💡 TIPS & BEST PRACTICES

### For Quotation Creation:
1. **Always select the right template type** for your client (Government, Standard, EPC, etc.)
2. **Load products from master** to save time and ensure consistency
3. **Review terms & conditions** for each client type
4. **Use internal notes** to set follow-up reminders
5. **Save as Draft** if you need to review later
6. **Change status to "Sent to Client"** when you email the quotation

### For Client Management:
1. **Add all regular clients** to the master database
2. **Include complete contact details** for easy communication
3. **Add payment terms** to auto-populate in quotations
4. **Keep GST numbers updated** for compliance

### For Product Management:
1. **Add all standard products** you regularly quote
2. **Include accurate HSN codes** for GST compliance
3. **Update base rates** regularly based on market prices
4. **Use clear descriptions** with sizes and specifications

### For Better Workflow:
1. **Use Dashboard daily** to track progress
2. **Filter quotations by status** to prioritize follow-ups
3. **Download PDFs immediately** after creating quotations
4. **Clone (via edit)** similar quotations to save time
5. **Keep notes updated** for better client service

---

## 🎯 COMMON WORKFLOWS

### Scenario 1: New Tender Response
1. Dashboard → Create Quotation
2. Select "Government Tender Quotation" template
3. Select client (e.g., MSEDCL)
4. Add tender reference number
5. Load products from master
6. Adjust quantities as per tender
7. Review government-specific terms
8. Save & Download PDF
9. Submit to client

### Scenario 2: Repeat Order Quote
1. Quotations → Find previous quotation
2. Click Edit
3. Update quotation date and validity
4. Adjust quantities if needed
5. Update prices if changed
6. Save as new quotation (new number auto-generated)
7. Download PDF

### Scenario 3: Client Follow-up
1. Dashboard → View recent quotations
2. Filter by "Sent to Client" status
3. Check follow-up dates in notes
4. Contact clients due for follow-up
5. Update status based on feedback

---

## 🆘 TROUBLESHOOTING

### Issue: Client details not showing
**Solution:** Make sure you've selected a client from the dropdown first.

### Issue: Calculations not updating
**Solution:** Ensure you've entered valid numbers in Quantity and Rate fields.

### Issue: PDF not downloading
**Solution:** Check your browser's download settings. Allow downloads from this site.

### Issue: Product not loading
**Solution:** Verify the product exists in Product Master first.

### Issue: Search not working
**Solution:** Try refreshing the page. Clear browser cache if needed.

---

## 📞 SUPPORT & ASSISTANCE

For any questions or issues:
- Review this User Guide
- Check the FEATURES.md file for complete feature list
- Check the README.md for technical details

---

## 🎓 TRAINING CHECKLIST

**Day 1: Basics**
- ✅ Navigate through all menu items
- ✅ View Dashboard statistics
- ✅ Browse existing quotations
- ✅ View client and product masters

**Day 2: Client & Product Setup**
- ✅ Add 5 new clients
- ✅ Add 10 new products
- ✅ Edit existing entries
- ✅ Practice searching and filtering

**Day 3: Quotation Creation**
- ✅ Create 3 standard quotations
- ✅ Create 1 government tender quotation
- ✅ Practice loading products from master
- ✅ Generate PDFs

**Day 4: Advanced Features**
- ✅ Edit and revise quotations
- ✅ Customize terms & conditions
- ✅ Use all status types
- ✅ Practice with discounts and freight

**Day 5: Real Work**
- ✅ Use for actual client quotations
- ✅ Establish your own workflow
- ✅ Customize templates as needed

---

**You're now ready to use the Hyphen Cables Quotation Management System!**

Happy Quoting! 🎉

# User Guide - Duplicate Customer Prevention

## What's Changed?

Your system now **prevents duplicate customer creation** when creating orders for existing customers. This means:

✅ No more duplicate "John Doe" customers in your system  
✅ Cleaner customer list and accurate customer count  
✅ Better order tracking and customer analytics  
✅ Faster order creation with pre-filled customer information  

---

## How It Works

### Scenario 1: Creating New Order from Customer Detail Page

**Before** (What used to happen):
1. You open customer "John Doe" detail page
2. Click "New Order"
3. Select order type
4. Fill in customer information again
5. Submit
6. ❌ A NEW duplicate "John Doe" customer might be created
7. ❌ Both customers now exist in system

**After** (What happens now):
1. You open customer "John Doe" detail page
2. Click "New Order"
3. ✅ Customer information is already pre-filled from customer detail
4. Select order type
5. Submit
6. ✅ Order is created for the SAME "John Doe"
7. ✅ No duplicate customer created

---

### Scenario 2: Uploading Invoice for Existing Customer

**Before** (What used to happen):
1. You open customer "John Doe" detail page
2. Click "Upload Invoice"
3. Upload invoice with customer name "John Doe"
4. System extracts customer info
5. ❌ Creates NEW customer even though "John Doe" already exists
6. ❌ Now you have 2 "John Doe" customers

**After** (What happens now):
1. You open customer "John Doe" detail page
2. Click "Upload Invoice"
3. Upload invoice with any customer information
4. System extracts customer info
5. ✅ Recognizes that "John Doe" already exists
6. ✅ Uses the EXISTING "John Doe" customer
7. ✅ Updates their contact info from invoice if needed
8. ✅ Invoice linked to correct customer

---

### Scenario 3: Starting Order from Started Orders Dashboard

**Before** (What used to happen):
1. You start order with plate number
2. Later go to started_order_detail page
3. Upload invoice for that order
4. ❌ A new customer might be created
5. ❌ Order now linked to new duplicate customer

**After** (What happens now):
1. You start order with plate number
2. Later go to started_order_detail page
3. Upload invoice for that order
4. ✅ System recognizes the existing customer
5. ✅ Uses the SAME customer
6. ✅ Invoice properly linked to correct customer

---

## Detailed Workflows

### Workflow 1: New Order for Existing Customer

```
Step 1: Customer List
┌─────────────────────────────┐
│ Select "John Doe"           │
│ (Existing Customer ID: 123) │
└────────────┬────────────────┘
             │
             ▼
Step 2: Customer Detail Page
┌─────────────────────────────┐
│ John Doe                    │
│ Phone: 255-712-345678       │
│                             │
│ [New Order] ← Click here    │
└────────────┬────────────────┘
             │
             ▼
Step 3: Order Create Page (Automatic)
┌─────────────────────────────┐
│ New Order for John Doe      │
│                             │
│ Name: John Doe ✓ (Pre-filled)
│ Phone: 255-712-345678 ✓     │
│ Email: (auto-filled if available) │
│                             │
│ Select Order Type:          │
│ ○ New Order                 │
│ ○ Upload Invoice            │
│ ○ Quick Start               │
└─────────────────────────────┘

Result: ✅ Order created for John Doe (ID: 123)
        ✅ NO duplicate customer created
```

### Workflow 2: Upload Invoice for Existing Customer

```
Step 1: Customer Detail Page
┌─────────────────────────────┐
│ John Doe                    │
│ (ID: 123)                   │
│                             │
│ [Upload Invoice] ← Click    │
└────────────┬────────────────┘
             │
             ▼
Step 2: Select & Upload Invoice
┌─────────────────────────────┐
│ Drop invoice file or browse │
│ (PDF, PNG, JPG accepted)    │
└────────────┬────���───────────┘
             │
             ▼
Step 3: Extract Data
┌─────────────────────────────┐
│ Extracting invoice...       │
│ - Customer Name             │
│ - Phone Number              │
│ - Invoice Amount            │
│ - Line Items                │
└────────────┬────────────────┘
             │
             ▼
Step 4: Review & Edit
┌─────────────────────────────┐
│ Extracted Data:             │
│ Name: John Doe              │
│ Phone: 255712345678         │
│ Net: 1000.00                │
│ VAT: 180.00                 │
│ Total: 1180.00              │
│                             │
│ [Create Order] ← Click      │
└────────────┬────────────────┘
             │
             ▼
Step 5: Create Order
┌─────────────────────────────┐
│ ✅ Recognized existing      │
│    customer "John Doe"      │
│ ✅ Using customer ID: 123   │
│ ✅ Creating invoice         │
│ ✅ Creating order           │
└────────────┬────────────────┘
             │
             ▼
Result: ✅ Invoice created
        ✅ Order created
        ✅ NO duplicate customer
        ✅ Customer contact info updated
```

### Workflow 3: Start Order, Then Update with Invoice

```
Step 1: Started Orders Dashboard
┌─────────────────────────────┐
│ Orders Started Today:       │
│ • T ABC 123 (John Doe)      │
│ • T XYZ 456 (Jane Smith)    │
└────────────┬────────────────┘
             │
Step 2: Click on Order
┌─────────────────────────────┐
│ Order: START-001            │
│ Plate: T ABC 123            │
│ Customer: John Doe (ID: 123)│
│ Status: Started             │
│                             │
│ [Upload Invoice] ← Click    │
└────────────┬────────────────┘
             │
Step 3-5: Upload & Extract
(Same as Workflow 2)
             │
             ▼
Result: ✅ Invoice linked to original order
        ✅ Customer NOT duplicated
        ✅ Order updated with invoice data
```

---

## Benefits You'll See

### 1. Cleaner Customer List
**Before**:
```
Customer List:
- John Doe (ID: 1)
- John Doe (ID: 456)  ← Duplicate!
- Jane Smith (ID: 2)
- Jane Smith (ID: 789) ← Duplicate!
- Mike Johnson (ID: 3)
- Mike Johnson (ID: 901) ← Duplicate!
```

**After**:
```
Customer List:
- Jane Smith (ID: 2)
- John Doe (ID: 1)
- Mike Johnson (ID: 3)
```

### 2. Accurate Dashboard Reports
**Before**: Your "Total Customers" count was inflated due to duplicates  
**After**: "Total Customers" reflects actual unique customers

### 3. Better Customer Analytics
**Before**: Orders for "John Doe" scattered between duplicate customers  
**After**: All "John Doe" orders shown together

### 4. Faster Order Creation
**Before**: Had to re-enter customer info when creating orders  
**After**: Customer info pre-filled, just select order type

---

## What Stays the Same

- ✅ All your existing orders are preserved
- ✅ All your existing customers remain
- ✅ All your existing invoices remain
- ✅ Customer creation is still possible for new customers
- ✅ Invoice upload is still possible with improvements

---

## Common Scenarios

### Scenario A: Customer with Multiple Vehicles
```
John Doe (ID: 123)
├── Vehicle 1: Toyota Corolla (T ABC 123)
├── Vehicle 2: Honda Civic (T XYZ 456)
└── Vehicle 3: Nissan Altima (T DEF 789)

When you start order for T ABC 123:
✅ System recognizes John Doe (ID: 123)
✅ Creates order for SAME John Doe
✅ No duplicate "John Doe" created
```

### Scenario B: Customer with Same Name but Different Phone
```
John Doe - Phone: 255-712-111111 (ID: 1)
John Doe - Phone: 255-712-222222 (ID: 2)

↑ These are treated as DIFFERENT customers (correct!)
Because they have different phone numbers

When you create order for John Doe (255-712-111111):
✅ System matches by name + phone
✅ Uses correct John Doe (ID: 1)
✅ No confusion with ID: 2
```

### Scenario C: Customer Contact Info Update
```
John Doe (ID: 123)
- Phone: 255-712-345678 ✓
- Email: (empty)
- Address: (empty)

When you upload invoice with:
- Customer: John Doe
- Email: john@example.com
- Address: 123 Main St

System does:
✅ Recognizes existing John Doe (ID: 123)
✅ Uses same customer
✅ Updates email: john@example.com
✅ Updates address: 123 Main St
✅ Preserves phone: 255-712-345678

Result: One John Doe with complete info!
```

---

## FAQ

### Q: Will my old duplicate customers be deleted?
**A**: No. Your existing data is preserved. Only new orders will avoid creating duplicates. You can manually merge old duplicates if needed (contact support for assistance).

### Q: Why does it match by phone number?
**A**: Phone + Name is the most reliable way to identify unique customers. Many people can have the same name, but name + phone combination is almost always unique.

### Q: What if a customer's phone number changes?
**A**: The system will treat it as a different phone number. You can:
1. Manually update the phone in customer profile
2. Contact support to merge duplicate records

### Q: Can I still create new customers?
**A**: Yes! When you provide customer information that doesn't match any existing customer (by name + phone), a new customer is automatically created.

### Q: What if I want to force create a duplicate?
**A**: The system prevents this to protect data quality. If you truly need separate customer records for the same person, contact support to manually create or merge records.

### Q: How does invoice extraction recognize customers?
**A**: The system:
1. Extracts customer name and phone from invoice
2. Searches for existing customer with same name + phone
3. If found: Uses existing customer (no duplicate)
4. If not found: Creates new customer

### Q: Can I upload invoice for a different customer?
**A**: When on a customer's detail page and uploading invoice, the system uses that customer. To upload for a different customer, navigate to that customer's page first.

---

## Still Have Questions?

If something seems off or you encounter any issues:

1. **Check your customer list** to verify no duplicates were created
2. **Review recent orders** to ensure they're linked to correct customers
3. **Check invoice links** to verify they're attached to correct orders

For technical support or to report issues, contact your administrator or support team.

---

## Summary

Your system now:
✅ Prevents duplicate customer creation  
✅ Intelligently recognizes existing customers  
✅ Automatically pre-fills customer information  
✅ Updates customer profiles with extracted invoice data  
✅ Maintains clean, accurate customer records  

This results in better order tracking, accurate reporting, and a faster workflow for your team.

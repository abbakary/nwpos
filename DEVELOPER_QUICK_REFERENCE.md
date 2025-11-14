# Developer Quick Reference - Duplicate Customer Prevention

## Quick Overview
The system now prevents duplicate customer creation by:
1. **Supporting pre-selected customers** via `customer_id` parameter
2. **Centralizing deduplication** through `CustomerService.create_or_get_customer()`
3. **Prioritizing existing customers** when available

---

## Key Functions

### 1. Customer Service (Primary Deduplication)
**Location**: `tracker/services/customer_service.py`

```python
# Main method - handles both creation and deduplication
customer, created = CustomerService.create_or_get_customer(
    branch=user_branch,
    full_name=customer_name,
    phone=customer_phone,
    email=customer_email,
    address=customer_address,
    customer_type=customer_type,
    organization_name=org_name,
    tax_number=tax_num,
    personal_subtype=personal_subtype,
    create_if_missing=True  # Only create if not found
)

# Returns: (customer_obj, is_newly_created)
```

### 2. Finding Duplicate Customers
```python
# Find by name and phone (primary method)
existing_customer = CustomerService.find_duplicate_customer(
    branch=user_branch,
    full_name=full_name,
    phone=phone,
    organization_name=org_name,
    tax_number=tax_num,
    customer_type=customer_type
)

# Find by name and plate number
existing_customer = CustomerService.find_customer_by_name_and_plate(
    branch=user_branch,
    full_name=full_name,
    plate_number=plate_number
)

# Find by name only (fallback)
existing_customer = CustomerService.find_customer_by_name_only(
    branch=user_branch,
    full_name=full_name
)
```

### 3. Vehicle Service
```python
vehicle = VehicleService.create_or_get_vehicle(
    customer=customer,
    plate_number=plate_number,
    make=make,
    model=model,
    vehicle_type=vehicle_type
)
```

### 4. Order Service
```python
order = OrderService.create_order(
    customer=customer,
    order_type='service',  # or 'sales', 'inquiry'
    branch=user_branch,
    vehicle=vehicle,
    description=description,
    estimated_duration=estimated_duration,
    priority=priority
)
```

---

## API Endpoints

### Invoice Upload with Pre-Selected Customer

**POST** `/tracker/api/invoices/create-from-upload/`

```python
form_data = {
    'customer_id': 123,  # Pre-selected customer (PREVENTS DUPLICATES)
    'customer_name': 'John Doe',  # Used for updating if customer_id not provided
    'customer_phone': '255712345678',
    'invoice_number': 'INV-2024-001',
    'invoice_date': '2024-01-15',
    'subtotal': '1000.00',
    'tax_amount': '180.00',
    'total_amount': '1180.00',
    # ... other invoice fields
}
```

**Key Points**:
- If `customer_id` provided: Uses existing customer (no duplicates)
- If `customer_id` NOT provided: Searches by name+phone, creates if not found
- Customer contact info is enriched with extracted data

### Order Creation from Modal with Pre-Selected Customer

**POST** `/tracker/api/orders/create-from-modal/`

```python
form_data = {
    'customer_id': 123,  # Pre-selected customer (PREVENTS DUPLICATES)
    'order_type': 'upload',  # or 'service', 'sales', 'inquiry'
    'subtotal': '1000.00',
    'tax_amount': '180.00',
    'total_amount': '1180.00',
    # ... other order fields
}
```

**Key Points**:
- If `customer_id` provided: Uses existing customer directly
- Optionally updates customer info with more complete extracted data
- No customer creation logic triggered if `customer_id` provided

---

## View Flows

### Flow 1: Order Creation with Pre-Selected Customer
```
URL: /customers/{customer_id}/order/new/
View: create_order_for_customer(request, pk)
Process:
  1. Get customer by pk (enforced at URL level)
  2. Display order form with customer pre-filled
  3. On submit: bind order to this customer (no duplication possible)
Result: ✅ No duplicate customer created
```

### Flow 2: Invoice Upload with Pre-Selected Customer
```
URL: Customer Detail Page
View: customer_detail() → template passes customer_id to JavaScript
JavaScript: Passes customer_id to api_extract_invoice_preview()
Endpoint: /tracker/api/invoices/create-from-upload/
View: api_create_invoice_from_upload(request)
Process:
  1. Check for customer_id parameter
  2. If found: Use existing customer
  3. If not found: Search by name+phone
  4. Create invoice for that customer
Result: ✅ Existing customer used, no duplicate created
```

### Flow 3: Order Creation from Modal
```
URL: /customers/{customer_id}/order/new/
Form: Shows order type selection
JavaScript: Passes customer_id to api_create_order_from_modal()
Endpoint: /tracker/api/orders/create-from-modal/
View: api_create_order_from_modal(request)
Process:
  1. Check for customer_id parameter
  2. If found: Use existing customer, skip creation logic
  3. If not found: Create or get by name+phone
  4. Create order for that customer
Result: ✅ No duplicate customer created
```

---

## Code Patterns

### Pattern 1: Pre-Selected Customer (Safe)
```python
@login_required
def my_view(request, customer_id):
    # Get customer (fail if not found)
    customer = get_object_or_404(Customer, id=customer_id)
    
    # No customer creation logic needed
    # Just use this customer
    order = Order.objects.create(customer=customer, ...)
```

### Pattern 2: Customer ID from POST (Safer)
```python
@login_required
def my_api_view(request):
    customer_id = request.POST.get('customer_id')
    
    if customer_id:
        # Prefer pre-selected customer
        customer = Customer.objects.get(id=int(customer_id))
    else:
        # Fallback: create or get by other criteria
        customer, _ = CustomerService.create_or_get_customer(...)
```

### Pattern 3: Deduplication (Recommended)
```python
@login_required
def my_invoice_view(request):
    customer_name = request.POST.get('customer_name')
    customer_phone = request.POST.get('customer_phone')
    
    # Always use centralized service
    customer, created = CustomerService.create_or_get_customer(
        branch=get_user_branch(request.user),
        full_name=customer_name,
        phone=customer_phone,
        email=request.POST.get('email'),
        create_if_missing=True
    )
    
    # Use customer (either found or created)
    invoice = Invoice.objects.create(customer=customer, ...)
```

---

## Testing Checklist

### Test 1: Pre-Selected Customer Usage
- [ ] Navigate to customer detail page
- [ ] Click "New Order" with customer_id in URL
- [ ] Verify customer pre-filled in form
- [ ] Submit form
- [ ] Verify order linked to original customer (no duplicate)

### Test 2: Invoice Upload with Pre-Selected
- [ ] Navigate to customer detail page
- [ ] Click "Upload Invoice"
- [ ] Upload invoice with different customer name
- [ ] Verify original customer is used (not creating new one)
- [ ] Check customer contact info updated if needed

### Test 3: Started Order Detail
- [ ] Start order with plate number
- [ ] Go to started_order_detail
- [ ] Upload invoice for that order
- [ ] Verify existing customer preserved
- [ ] Verify no duplicate customer created

### Test 4: Fallback Deduplication
- [ ] Go to order_create without pre-selected customer
- [ ] Search and select existing customer from list
- [ ] Upload invoice with that customer's info
- [ ] Verify existing customer reused
- [ ] Verify no duplicate created

### Test 5: New Customer Creation
- [ ] Go to order_create page
- [ ] Upload invoice with completely new customer
- [ ] Verify only ONE new customer record created
- [ ] Check customer properly linked to invoice and order

---

## Common Mistakes to Avoid

❌ **Don't**: Always create new customer without checking
```python
# WRONG: This creates duplicates!
customer = Customer.objects.create(
    full_name=customer_name,
    phone=customer_phone,
    ...
)
```

✅ **Do**: Use centralized service
```python
# RIGHT: Uses or finds existing customer
customer, created = CustomerService.create_or_get_customer(
    branch=user_branch,
    full_name=customer_name,
    phone=customer_phone,
    ...
)
```

---

❌ **Don't**: Ignore customer_id parameter
```python
# WRONG: Ignores pre-selected customer
def my_view(request):
    customer_name = request.POST.get('customer_name')
    customer = Customer.objects.create(...)  # Creates new!
```

✅ **Do**: Check for customer_id first
```python
# RIGHT: Respects pre-selected customer
def my_view(request):
    customer_id = request.POST.get('customer_id')
    if customer_id:
        customer = Customer.objects.get(id=customer_id)
    else:
        customer, _ = CustomerService.create_or_get_customer(...)
```

---

❌ **Don't**: Match only by name
```python
# WRONG: Duplicates if same name, different person
customer = Customer.objects.get(full_name=name)
```

✅ **Do**: Match by name + phone
```python
# RIGHT: More accurate customer matching
customer = CustomerService.find_duplicate_customer(
    branch=branch,
    full_name=full_name,
    phone=phone  # Required for matching
)
```

---

## Debugging Tips

### Check Customer Creation Logs
```python
# Look for these log messages
logger.info(f"Using pre-selected customer {customer.id}")
logger.info(f"Found existing customer for invoice upload: {customer.id}")
logger.info(f"Created new customer from invoice upload: {customer.id}")
```

### Verify Database Uniqueness
```python
# Check the constraint in database
SHOW CREATE TABLE tracker_customer;

# Should show:
# CONSTRAINT `uniq_customer_identity` UNIQUE (`branch_id`, `full_name`, `phone`, `organization_name`, `tax_number`)
```

### Test Phone Normalization
```python
from tracker.utils import normalize_phone

# These should match
phone1 = normalize_phone("255-712-345678")  # "255712345678"
phone2 = normalize_phone("+255 712 345678") # "255712345678"
assert phone1 == phone2
```

---

## Performance Considerations

### Database Queries
- `find_duplicate_customer()`: 1 indexed query (by branch + name + phone)
- `create_or_get_customer()`: 1-2 queries (find + create if needed)
- Vehicle creation: 1 indexed query
- Order creation: 1 query

### Optimization Tips
1. Use `select_related()` for customer lookups
2. Use `prefetch_related()` when loading related objects
3. Batch process multiple invoices together
4. Cache customer lookups if processing bulk data

### Example Optimized Query
```python
# Instead of multiple queries
customer = Customer.objects.get(id=customer_id)

# Use select_related for related fields
orders = Order.objects.select_related('customer').filter(customer=customer)
```

---

## Further Documentation
- See: `DUPLICATE_CUSTOMER_FIX_IMPLEMENTATION.md` for architecture details
- See: `tracker/services/customer_service.py` for implementation
- See: `tracker/views_start_order.py` for endpoint examples
- See: `tracker/views_invoice_upload.py` for invoice flow examples

# GIẢI THÍCH CODE - WEBSITE BÁN ĐIỆN THOẠI NAMTECH

## 1. KIẾN TRÚC TỔNG THỂ

### 1.1. Mô hình kiến trúc phân lớp (Layered Architecture)

Dự án được xây dựng theo mô hình kiến trúc phân lớp, chia thành 4 lớp chính:

- **eCommerce.Core**: Lớp Domain/Entities - chứa các thực thể nghiệp vụ và interfaces
- **eCommerce.Application**: Lớp Business Logic - chứa các service xử lý logic nghiệp vụ
- **eCommerce.Infrastructure**: Lớp Data Access - chứa repository và truy cập cơ sở dữ liệu
- **eCommerce.Web**: Lớp Presentation - giao diện người dùng (Razor Pages, Controllers)

**Lợi ích của kiến trúc này:**
- Tách biệt rõ ràng các trách nhiệm (Separation of Concerns)
- Dễ bảo trì và mở rộng
- Có thể test từng lớp độc lập
- Giảm sự phụ thuộc giữa các thành phần

---

## 2. LỚP CORE - ENTITIES VÀ DOMAIN MODELS

### 2.1. Entity Product (Sản phẩm)

**File:** `eCommerce.Core/Entities/Product.cs`

```csharp
public class Product
{
    public int Id { get; set; }
    public string Name { get; set; }
    public string Description { get; set; }
    public decimal Price { get; set; }
    public int StockQuantity { get; set; }
    public int MinStockLevel { get; set; } = 10;
    public bool IsAvailable => StockQuantity > 0;
    public int CategoryId { get; set; }
    public Category? Category { get; set; }
    public int? BrandId { get; set; }
    public Brand? Brand { get; set; }
    public string Color { get; set; }
    public string Size { get; set; }
    public bool IsNew { get; set; }
    public bool IsOnSale { get; set; }
    public decimal? OldPrice { get; set; }
    public int DiscountPercent { get; set; }
    public double AverageRating { get; set; }
    public int ReviewCount { get; set; }
    public Dictionary<string, string> Specifications { get; set; }
}
```

**Giải thích:**
- `Product` là entity chính đại diện cho sản phẩm điện thoại
- Sử dụng Data Annotations (`[Required]`, `[MaxLength]`, `[Range]`) để validate dữ liệu
- `IsAvailable` là computed property tự động tính dựa trên `StockQuantity`
- Quan hệ với `Category` (nhiều sản phẩm thuộc 1 danh mục) và `Brand` (nhiều sản phẩm thuộc 1 thương hiệu)
- `Specifications` lưu thông số kỹ thuật dưới dạng Dictionary, được serialize thành JSON trong database

### 2.2. Entity Order (Đơn hàng)

**File:** `eCommerce.Core/Entities/Order.cs`

```csharp
public class Order
{
    public int Id { get; set; }
    public string? UserId { get; set; }
    public ApplicationUser? Customer { get; set; }
    public DateTime CreatedAt { get; set; } = DateTime.UtcNow;
    public string PaymentMethod { get; set; } = "COD";
    public string PaymentStatus { get; set; } = "Chưa thanh toán";
    public string Status { get; set; } = "Đang chờ";
    public string ShippingName { get; set; }
    public string ShippingAddress { get; set; }
    public string ShippingMethod { get; set; } = "standard";
    public decimal SubTotal { get; set; }
    public decimal Discount { get; set; }
    public decimal ShippingFee { get; set; }
    public string? VoucherCode { get; set; }
    public decimal Total { get; set; }
    public List<OrderItem> Items { get; set; } = new();
}
```

**Giải thích:**
- `Order` đại diện cho đơn hàng của khách hàng
- Quan hệ 1-nhiều với `OrderItem` (một đơn hàng có nhiều sản phẩm)
- Quan hệ nhiều-1 với `ApplicationUser` (một user có nhiều đơn hàng)
- Lưu trữ thông tin thanh toán, vận chuyển, và tổng tiền
- `PaymentMethod` hỗ trợ: COD, Card, VNPay

### 2.3. Entity Voucher (Mã giảm giá)

**File:** `eCommerce.Core/Entities/Voucher.cs`

```csharp
public class Voucher
{
    public int Id { get; set; }
    public string Code { get; set; }
    public string Description { get; set; }
    public decimal? DiscountPercent { get; set; }  // Giảm theo %
    public decimal? DiscountAmount { get; set; }   // Giảm số tiền cố định
    public decimal MinOrderValue { get; set; }     // Đơn hàng tối thiểu
    public decimal? MaxDiscountAmount { get; set; } // Giới hạn số tiền giảm tối đa
    public int MaxUsage { get; set; }              // Số lần sử dụng tối đa
    public int UsedCount { get; set; }             // Số lần đã sử dụng
    public int MaxUsagePerUser { get; set; }       // Số lần mỗi user được dùng
    public DateTime StartDate { get; set; }
    public DateTime ExpiryDate { get; set; }
    public bool IsActive { get; set; }
    public string? Vung { get; set; }              // Vùng áp dụng
}
```

**Giải thích:**
- Hỗ trợ 2 loại giảm giá: theo phần trăm hoặc số tiền cố định
- Có cơ chế kiểm soát: đơn hàng tối thiểu, số lần sử dụng, vùng áp dụng
- `Vung` cho phép giới hạn voucher theo khu vực địa lý

### 2.4. Entity CartItem (Giỏ hàng)

**File:** `eCommerce.Core/Entities/CartItem.cs`

```csharp
public class CartItem
{
    public int ProductId { get; set; }
    public string Name { get; set; }
    public decimal Price { get; set; }
    public int Quantity { get; set; }
    public string ImageUrl { get; set; }
    public decimal LineTotal => Price * Quantity;  // Tính tổng tiền của dòng
}
```

**Giải thích:**
- `CartItem` là class đơn giản để lưu thông tin sản phẩm trong giỏ hàng
- `LineTotal` là computed property tự động tính tổng tiền
- Không lưu trực tiếp vào database, mà lưu trong Session/Cookie

---

## 3. LỚP INFRASTRUCTURE - DATA ACCESS

### 3.1. AppDbContext (Database Context)

**File:** `eCommerce.Infrastructure/Data/AppDbContext.cs`

```csharp
public class AppDbContext : IdentityDbContext<ApplicationUser>
{
    public DbSet<Product> Products { get; set; }
    public DbSet<Order> Orders { get; set; }
    public DbSet<Category> Categories { get; set; }
    public DbSet<Brand> Brands { get; set; }
    public DbSet<Voucher> Vouchers { get; set; }
    // ... các DbSet khác
}
```

**Giải thích:**
- Kế thừa từ `IdentityDbContext<ApplicationUser>` để tích hợp ASP.NET Core Identity
- Mỗi `DbSet<T>` đại diện cho một bảng trong database
- Sử dụng Entity Framework Core để quản lý database

**Cấu hình đặc biệt:**
```csharp
modelBuilder.Entity<Product>()
    .Property(p => p.Specifications)
    .HasConversion(
        v => JsonSerializer.Serialize(v, null),
        v => JsonSerializer.Deserialize<Dictionary<string, string>>(v, null)
    );
```
- Chuyển đổi `Specifications` (Dictionary) thành JSON string khi lưu vào database

### 3.2. Repository Pattern - ProductRepository

**File:** `eCommerce.Infrastructure/Data/ProductRepository.cs`

**Interface:**
```csharp
public interface IProductRepository
{
    Task<Product?> GetByIdAsync(int id);
    Task<IEnumerable<Product>> GetAllAsync();
    Task AddAsync(Product product);
    Task UpdateAsync(Product product);
    Task DeleteAsync(int id);
    Task<IEnumerable<Product>> GetFilteredAsync(...);
}
```

**Implementation:**
```csharp
public class ProductRepository : IProductRepository
{
    private readonly AppDbContext _context;
    
    public async Task<Product?> GetByIdAsync(int id)
    {
        return await _context.Products
            .Include(p => p.Category)  // Eager loading
            .Include(p => p.Brand)
            .FirstOrDefaultAsync(p => p.Id == id);
    }
    
    public async Task<IEnumerable<Product>> GetFilteredAsync(
        int? categoryId, int? brandId, string color, 
        string size, decimal? minPrice, decimal? maxPrice, string sortBy)
    {
        var query = _context.Products
            .Include(p => p.Category)
            .Include(p => p.Brand)
            .AsQueryable();
        
        // Áp dụng các bộ lọc động
        if (categoryId.HasValue && categoryId > 0)
            query = query.Where(p => p.CategoryId == categoryId.Value);
        
        if (brandId.HasValue && brandId > 0)
            query = query.Where(p => p.BrandId == brandId.Value);
        
        // ... các bộ lọc khác
        
        // Sắp xếp
        switch (sortBy)
        {
            case "price-asc":
                query = query.OrderBy(p => p.Price);
                break;
            case "price-desc":
                query = query.OrderByDescending(p => p.Price);
                break;
            // ...
        }
        
        return await query.AsNoTracking().ToListAsync();
    }
}
```

**Giải thích:**
- **Repository Pattern**: Tách biệt logic truy cập database khỏi business logic
- **Eager Loading**: Sử dụng `.Include()` để tải kèm dữ liệu liên quan (Category, Brand) trong một query
- **AsNoTracking()**: Tối ưu hiệu suất khi chỉ đọc dữ liệu, không cần tracking thay đổi
- **Dynamic Query**: Xây dựng query động dựa trên các tham số lọc, tránh N+1 query problem

---

## 4. LỚP APPLICATION - BUSINESS LOGIC

### 4.1. ProductService

**File:** `eCommerce.Application/Services/ProductService.cs`

```csharp
public interface IProductService
{
    Task<Product?> GetProductByIdAsync(int id);
    Task<IEnumerable<Product>> GetAllProductsAsync();
    Task CreateProductAsync(Product product);
    Task UpdateProductAsync(Product product);
    Task DeleteProductAsync(int id);
}

public class ProductService : IProductService
{
    private readonly IProductRepository _productRepository;
    
    public ProductService(IProductRepository productRepository)
    {
        _productRepository = productRepository;
    }
    
    public async Task<Product?> GetProductByIdAsync(int id)
    {
        return await _productRepository.GetByIdAsync(id);
    }
    // ... các method khác
}
```

**Giải thích:**
- Service layer đóng vai trò trung gian giữa Presentation và Data Access
- Hiện tại chỉ delegate cho Repository, nhưng có thể thêm business rules sau:
  - Validate dữ liệu trước khi lưu
  - Tính toán giá sau khi áp dụng discount
  - Gửi thông báo khi sản phẩm hết hàng
- Sử dụng Dependency Injection để inject Repository

### 4.2. OrderService

**File:** `eCommerce.Application/Services/OrderService.cs`

```csharp
public class OrderService : IOrderService
{
    private readonly IOrderRepository _orderRepository;
    private readonly ILoyaltyService? _loyaltyService;
    
    public async Task UpdatePaymentStateAsync(int orderId, string status, 
        string paymentStatus, DateTime? paidAt = null)
    {
        await _orderRepository.UpdatePaymentStateAsync(orderId, status, paymentStatus, paidAt);
        
        // Tích điểm khi thanh toán thành công
        if (paymentStatus == "Đã thanh toán" && _loyaltyService != null)
        {
            var order = await _orderRepository.GetByIdAsync(orderId);
            if (order != null && !string.IsNullOrEmpty(order.UserId))
            {
                await _loyaltyService.AwardPointsForOrderAsync(
                    order.UserId, orderId, order.Total);
            }
        }
    }
}
```

**Giải thích:**
- Tích hợp với LoyaltyService để tự động tích điểm khi đơn hàng được thanh toán
- Thực hiện business logic: sau khi cập nhật trạng thái thanh toán, tự động tích điểm cho khách hàng
- Sử dụng optional dependency (`ILoyaltyService?`) để tránh lỗi nếu service chưa được cấu hình

---

## 5. LỚP WEB - PRESENTATION LAYER

### 5.1. CartService (Quản lý giỏ hàng)

**File:** `eCommerce.Web/Services/CartService.cs`

**Cơ chế lưu trữ:**
- **Session**: Lưu tạm thời trong phiên làm việc
- **Cookie**: Lưu lâu dài (30 ngày) để giữ giỏ hàng khi user quay lại

```csharp
public class CartService : ICartService
{
    private const string SessionKey = "CartSession";
    private const string CookieKey = "CartCookie";
    
    public async Task AddToCartAsync(int productId, int quantity)
    {
        var cart = await GetCartAsync();
        var item = cart.FirstOrDefault(c => c.ProductId == productId);
        
        if (item == null)
        {
            // Thêm sản phẩm mới
            var product = await _productService.GetProductByIdAsync(productId);
            cart.Add(new CartItem { ... });
        }
        else
        {
            // Tăng số lượng nếu đã có
            item.Quantity += quantity;
        }
        
        SaveCart(cart);
    }
    
    private void SaveCart(List<CartItem> cart)
    {
        // Lưu vào Session
        var json = JsonSerializer.Serialize(cart);
        Session.SetString(SessionKey, json);
        
        // Lưu vào Cookie (bao gồm voucher và shipping)
        var envelope = new {
            items = cart,
            voucher = Session.GetString(VoucherKey) ?? string.Empty,
            shipping = Session.GetString(ShippingKey) ?? string.Empty
        };
        
        var cookieJson = JsonSerializer.Serialize(envelope);
        Response.Cookies.Append(CookieKey, cookieJson, new CookieOptions {
            Expires = DateTimeOffset.UtcNow.AddDays(30),
            HttpOnly = false,
            SameSite = SameSiteMode.Lax
        });
    }
}
```

**Giải thích:**
- **Session Storage**: Nhanh, tự động xóa khi đóng trình duyệt
- **Cookie Storage**: Persist giỏ hàng qua các phiên, giúp user không mất giỏ hàng
- **JSON Serialization**: Chuyển đổi object thành JSON để lưu trữ
- **Dual Storage**: Kết hợp Session và Cookie để vừa nhanh vừa bền

### 5.2. Razor Pages - Cart Page

**File:** `eCommerce.Web/Pages/Cart.cshtml.cs`

```csharp
public class CartModel : PageModel
{
    private readonly ICartService _cartService;
    private readonly AppDbContext _context;
    
    public async Task OnGetAsync()
    {
        // Lấy giỏ hàng từ Session/Cookie
        Items = await _cartService.GetCartAsync();
        SubTotal = Items.Sum(i => i.Price * i.Quantity);
        
        // Load voucher của user (nếu đã đăng nhập)
        if (User.Identity?.IsAuthenticated == true)
        {
            var userId = User.FindFirstValue(ClaimTypes.NameIdentifier);
            
            // Lọc voucher theo vùng của user
            var userRegion = Request.Cookies["region"] ?? "Toàn quốc";
            var dbUser = await _context.Users.FirstOrDefaultAsync(u => u.Id == userId);
            if (dbUser != null && !string.IsNullOrEmpty(dbUser.Vung))
                userRegion = dbUser.Vung;
            
            // Load và lọc voucher
            UserVouchers = await _context.UserVouchers
                .Include(uv => uv.Voucher)
                .Where(uv => uv.UserId == userId 
                    && !uv.IsUsed 
                    && uv.Voucher.IsActive
                    && uv.Voucher.ExpiryDate > DateTime.Now)
                .ToListAsync();
            
            // Lọc theo vùng
            UserVouchers = UserVouchers
                .Where(uv => string.IsNullOrEmpty(uv.Voucher.Vung)
                    || uv.Voucher.Vung.Equals("Toàn quốc", StringComparison.OrdinalIgnoreCase)
                    || uv.Voucher.Vung.Split(',').Contains(userRegion))
                .ToList();
        }
        
        // Tính discount nếu có voucher được áp dụng
        var appliedId = HttpContext.Session.GetInt32("AppliedUserVoucherId");
        if (appliedId.HasValue)
        {
            var userVoucher = UserVouchers.FirstOrDefault(uv => uv.Id == appliedId.Value);
            if (userVoucher != null)
                Discount = CalculateDiscount(userVoucher.Voucher, SubTotal);
        }
        
        Total = SubTotal - Discount;
    }
    
    public async Task<IActionResult> OnPostApplyVoucherAsync()
    {
        // Validate user đã đăng nhập
        if (User.Identity?.IsAuthenticated != true)
            return new JsonResult(new { success = false, message = "Vui lòng đăng nhập" });
        
        // Validate voucher
        var userVoucher = await _context.UserVouchers
            .Include(uv => uv.Voucher)
            .FirstOrDefaultAsync(uv => uv.Id == UserVoucherId 
                && uv.UserId == userId 
                && !uv.IsUsed);
        
        if (userVoucher == null || userVoucher.Voucher.ExpiryDate < DateTime.Now)
            return new JsonResult(new { success = false, message = "Voucher không hợp lệ" });
        
        // Kiểm tra đơn hàng tối thiểu
        var subTotal = Items.Sum(i => i.Price * i.Quantity);
        if (subTotal < userVoucher.Voucher.MinOrderValue)
            return new JsonResult(new { success = false, 
                message = $"Đơn hàng phải từ {userVoucher.Voucher.MinOrderValue:N0}₫" });
        
        // Áp dụng voucher
        HttpContext.Session.SetInt32("AppliedUserVoucherId", UserVoucherId);
        
        // Trả về JSON cho AJAX request
        var discount = CalculateDiscount(userVoucher.Voucher, subTotal);
        return new JsonResult(new {
            success = true,
            subtotal = subTotal.ToString("N0") + " ₫",
            discount = (-discount).ToString("N0") + " ₫",
            total = (subTotal - discount).ToString("N0") + " ₫"
        });
    }
}
```

**Giải thích:**
- **Razor Pages Model**: Kết hợp logic và view trong một class
- **OnGetAsync()**: Xử lý GET request, load dữ liệu để hiển thị
- **OnPostApplyVoucherAsync()**: Xử lý POST request khi user áp dụng voucher
- **AJAX Support**: Trả về JSON để cập nhật UI không cần reload trang
- **Voucher Filtering**: Lọc voucher theo vùng địa lý của user

### 5.3. Checkout Page (Thanh toán)

**File:** `eCommerce.Web/Pages/Checkout.cshtml.cs`

**Quy trình thanh toán:**

```csharp
public async Task<IActionResult> OnPostAsync()
{
    // 1. Kiểm tra giỏ hàng
    var hasCart = await PrepareCartSummaryAsync();
    if (!hasCart)
        return RedirectToPage("/Cart");
    
    // 2. Kiểm tra tồn kho
    foreach (var item in Items)
    {
        var hasStock = await _stockService.CheckStockAvailability(
            item.ProductId, item.Quantity);
        if (!hasStock)
        {
            ModelState.AddModelError(string.Empty, 
                $"Sản phẩm '{item.Name}' không đủ số lượng");
            return Page();
        }
    }
    
    // 3. Validate điểm thưởng (nếu có)
    if (PointsToRedeem > 0)
    {
        var loyaltyInfo = await _loyaltyService.GetOrCreateLoyaltyPointAsync(user.Id);
        if (PointsToRedeem > loyaltyInfo.TotalPoints)
        {
            ModelState.AddModelError(nameof(PointsToRedeem), 
                "Không đủ điểm");
            return Page();
        }
    }
    
    // 4. Xử lý theo phương thức thanh toán
    if (PaymentMethod == "cod")
    {
        var order = CreateOrderFromCart();
        order.PaymentMethod = "COD";
        order.PaymentStatus = "Chưa thanh toán";
        
        var orderId = await _orderService.PlaceOrderAsync(order);
        
        // Trừ tồn kho
        foreach (var item in Items)
        {
            await _stockService.DeductStock(
                item.ProductId, item.Quantity, orderId, userName);
        }
        
        // Đổi điểm (nếu có)
        if (PointsToRedeem > 0)
            await _loyaltyService.RedeemPointsAsync(user.Id, PointsToRedeem);
        
        // Đánh dấu voucher đã sử dụng
        await ProcessVoucherAfterOrderAsync(orderId);
        
        await _cartService.ClearCartAsync();
        return RedirectToPage("/Payment/Result", new { orderId, success = true });
    }
    
    if (PaymentMethod == "vnpay")
    {
        return await ProcessVnPayAsync();
    }
}
```

**Giải thích:**
- **Stock Validation**: Kiểm tra tồn kho trước khi đặt hàng
- **Points Redemption**: Cho phép đổi điểm thưởng thành tiền giảm giá (50 điểm = 1,000đ)
- **Order Creation**: Tạo đơn hàng với đầy đủ thông tin
- **Stock Deduction**: Trừ tồn kho ngay sau khi đặt hàng thành công
- **Voucher Processing**: Đánh dấu voucher đã sử dụng

### 5.4. VNPay Integration (Thanh toán trực tuyến)

**File:** `eCommerce.Web/Pages/Checkout.cshtml.cs` - Method `ProcessVnPayAsync()`

```csharp
private async Task<IActionResult> ProcessVnPayAsync()
{
    // 1. Tạo đơn hàng
    var order = CreateOrderFromCart();
    order.PaymentMethod = "VNPay";
    var orderId = await _orderService.PlaceOrderAsync(order);
    
    // 2. Trừ tồn kho
    foreach (var item in Items)
        await _stockService.DeductStock(item.ProductId, item.Quantity, orderId, userName);
    
    // 3. Lấy thông tin VNPay từ config
    var vnPayConfig = _configuration.GetSection("VnPay");
    var tmnCode = vnPayConfig["TmnCode"];
    var hashSecret = vnPayConfig["HashSecret"];
    var vnpUrl = vnPayConfig["BaseUrl"];
    
    // 4. Tạo các tham số thanh toán
    var vnpParams = new SortedList<string, string>
    {
        { "vnp_Version", "2.1.0" },
        { "vnp_Command", "pay" },
        { "vnp_TmnCode", tmnCode },
        { "vnp_Amount", ((long)(Total * 100)).ToString() },  // Chuyển sang xu
        { "vnp_CreateDate", DateTime.Now.ToString("yyyyMMddHHmmss") },
        { "vnp_CurrCode", "VND" },
        { "vnp_IpAddr", HttpContext.Connection.RemoteIpAddress?.ToString() },
        { "vnp_OrderInfo", $"Thanh toan don hang {orderId}" },
        { "vnp_ReturnUrl", returnUrl },
        { "vnp_TxnRef", orderId.ToString() }
    };
    
    // 5. Tạo chuỗi hash để bảo mật
    var hashData = new StringBuilder();
    foreach (var kv in vnpParams)
    {
        hashData.Append(WebUtility.UrlEncode(kv.Key));
        hashData.Append('=');
        hashData.Append(WebUtility.UrlEncode(kv.Value));
        hashData.Append('&');
    }
    hashData.Length -= 1;  // Xóa dấu & cuối
    
    // 6. Tính SecureHash bằng HMAC-SHA512
    string secureHash;
    using (var hmac = new HMACSHA512(Encoding.UTF8.GetBytes(hashSecret)))
    {
        var hashBytes = hmac.ComputeHash(Encoding.UTF8.GetBytes(hashData.ToString()));
        secureHash = string.Concat(hashBytes.Select(b => b.ToString("x2")));
    }
    
    // 7. Tạo URL redirect đến VNPay
    var redirectUrl = $"{vnpUrl}?{hashData}&vnp_SecureHash={secureHash}";
    return Redirect(redirectUrl);
}
```

**Giải thích:**
- **VNPay Integration**: Tích hợp cổng thanh toán VNPay
- **Amount Conversion**: Chuyển đổi VND sang xu (x100) vì VNPay yêu cầu
- **HMAC-SHA512**: Sử dụng thuật toán hash để bảo mật giao dịch
- **SecureHash**: Đảm bảo dữ liệu không bị giả mạo khi gửi đến VNPay
- **Redirect Flow**: Sau khi tạo đơn hàng, redirect user đến trang thanh toán VNPay

---

## 6. SIGNALR - CHAT REAL-TIME

### 6.1. ChatHub

**File:** `eCommerce.Web/Hubs/ChatHub.cs`

```csharp
[Authorize]
public class ChatHub : Hub
{
    private readonly AppDbContext _context;
    
    public async Task SendMessage(int productId, string content, string? imageUrl)
    {
        var userId = Context.User?.FindFirst(ClaimTypes.NameIdentifier)?.Value;
        var userName = Context.User?.Identity?.Name ?? "Anonymous";
        
        // Kiểm tra user có phải admin/seller không
        var isFromSeller = Context.User?.IsInRole("Admin") ?? false;
        
        // Lưu message vào database
        var message = new Message
        {
            ProductId = productId,
            SenderId = userId,
            SenderName = userName,
            Content = content,
            ImageUrl = imageUrl,
            CreatedAt = DateTime.UtcNow,
            IsFromSeller = isFromSeller
        };
        
        _context.Messages.Add(message);
        await _context.SaveChangesAsync();
        
        // Broadcast đến tất cả client đang xem sản phẩm này
        await Clients.Group($"product_{productId}").SendAsync("ReceiveMessage", new
        {
            id = message.Id,
            senderName = message.SenderName,
            content = message.Content,
            createdAt = message.CreatedAt,
            isFromSeller = message.IsFromSeller
        });
    }
    
    public async Task JoinProductChat(int productId)
    {
        await Groups.AddToGroupAsync(Context.ConnectionId, $"product_{productId}");
    }
    
    public async Task LeaveProductChat(int productId)
    {
        await Groups.RemoveFromGroupAsync(Context.ConnectionId, $"product_{productId}");
    }
}
```

**Giải thích:**
- **SignalR Hub**: Cho phép giao tiếp real-time giữa server và client
- **Groups**: Chia client thành các nhóm theo `productId`, chỉ những người xem cùng sản phẩm mới nhận được tin nhắn
- **Authorization**: Yêu cầu user phải đăng nhập mới được chat
- **Role-based**: Phân biệt tin nhắn từ seller (admin) và customer
- **Persistence**: Lưu tin nhắn vào database để có thể xem lại lịch sử

---

## 7. DEPENDENCY INJECTION VÀ CẤU HÌNH

### 7.1. Program.cs - Cấu hình ứng dụng

**File:** `eCommerce.Web/Program.cs`

```csharp
var builder = WebApplication.CreateBuilder(args);

// 1. Cấu hình Database
var connectionString = builder.Configuration.GetConnectionString("VietTechConnection");
var dbProvider = builder.Configuration["DatabaseProvider"];

builder.Services.AddDbContext<AppDbContext>(options =>
{
    if (dbProvider == "SQLServer")
        options.UseSqlServer(connectionString);
    else
        options.UseMySql(connectionString, ServerVersion.AutoDetect(connectionString));
});

// 2. Cấu hình Identity (Authentication)
builder.Services.AddDefaultIdentity<ApplicationUser>(options => 
    options.SignIn.RequireConfirmedAccount = false)
    .AddRoles<IdentityRole>()
    .AddEntityFrameworkStores<AppDbContext>();

// 3. Đăng ký Repositories
builder.Services.AddScoped<IProductRepository, ProductRepository>();
builder.Services.AddScoped<ICategoryRepository, CategoryRepository>();
builder.Services.AddScoped<IOrderRepository, OrderRepository>();
builder.Services.AddScoped<IBrandRepository, BrandRepository>();

// 4. Đăng ký Services
builder.Services.AddScoped<IProductService, ProductService>();
builder.Services.AddScoped<IOrderService, OrderService>();
builder.Services.AddScoped<ICartService, CartService>();
builder.Services.AddScoped<IVoucherService, VoucherService>();
builder.Services.AddScoped<ILoyaltyService, LoyaltyService>();
builder.Services.AddScoped<IStockService, StockService>();

// 5. Cấu hình Session và Cookie
builder.Services.AddHttpContextAccessor();
builder.Services.AddSession();

// 6. Cấu hình SignalR
builder.Services.AddSignalR();

// 7. Cấu hình Razor Pages và Controllers
builder.Services.AddRazorPages();
builder.Services.AddControllers();

var app = builder.Build();

// 8. Seed dữ liệu ban đầu
using (var scope = app.Services.CreateScope())
{
    var context = scope.ServiceProvider.GetRequiredService<AppDbContext>();
    var userManager = scope.ServiceProvider.GetRequiredService<UserManager<ApplicationUser>>();
    var roleManager = scope.ServiceProvider.GetRequiredService<RoleManager<IdentityRole>>();
    
    await DbInitializer.Initialize(context, userManager, roleManager);
}

// 9. Cấu hình Middleware Pipeline
app.UseStaticFiles();
app.UseRouting();
app.UseSession();
app.UseAuthentication();
app.UseAuthorization();

app.MapRazorPages();
app.MapControllers();
app.MapHub<ChatHub>("/chatHub");

app.Run();
```

**Giải thích:**
- **Dependency Injection**: Đăng ký tất cả services, repositories vào DI container
- **Lifetime Scopes**:
  - `AddScoped`: Tạo mới mỗi request (phù hợp cho Repository, Service)
  - `AddSingleton`: Tạo một lần, dùng chung (phù hợp cho EmailSender)
- **Database Provider**: Hỗ trợ cả SQL Server và MySQL
- **Identity Configuration**: Cấu hình xác thực người dùng với roles
- **Middleware Pipeline**: Thứ tự middleware rất quan trọng (Routing → Session → Auth → Authorization)

---

## 8. CÁC TÍNH NĂNG ĐẶC BIỆT

### 8.1. Loyalty Points System (Hệ thống điểm thưởng)

**Cơ chế hoạt động:**
- Tích điểm khi đơn hàng được thanh toán: 1% giá trị đơn hàng
- Đổi điểm: 50 điểm = 1,000đ giảm giá
- Lưu trữ trong bảng `LoyaltyPoint` và `PointTransaction`

### 8.2. Stock Management (Quản lý tồn kho)

**Tính năng:**
- Kiểm tra tồn kho trước khi đặt hàng
- Tự động trừ tồn kho khi đặt hàng thành công
- Lịch sử thay đổi tồn kho (`StockHistory`)
- Cảnh báo khi tồn kho thấp (`MinStockLevel`)

### 8.3. Push Notifications (Thông báo đẩy)

**Công nghệ:**
- Web Push API
- Service Worker (`sw.js`)
- Background service để gửi thông báo hàng loạt

### 8.4. Voucher System (Hệ thống mã giảm giá)

**Tính năng:**
- Hỗ trợ giảm theo % hoặc số tiền cố định
- Giới hạn theo vùng địa lý
- Giới hạn số lần sử dụng
- Kiểm tra đơn hàng tối thiểu
- Tự động đánh dấu đã sử dụng sau khi đặt hàng

---

## 9. GIAO DIỆN NGƯỜI DÙNG (USER INTERFACE)

### 9.1. Cấu trúc thư mục giao diện

Giao diện khách hàng được tổ chức trong thư mục `eCommerce.Web/Pages/` với cấu trúc Razor Pages:

```
eCommerce.Web/Pages/
├── Shared/              # Layout và components dùng chung
│   ├── _Layout.cshtml   # Layout chính cho toàn bộ trang
│   ├── _LoginPartial.cshtml  # Partial view đăng nhập/đăng ký
│   └── _ProductCard.cshtml  # Component hiển thị card sản phẩm
├── Index.cshtml         # Trang chủ
├── Products.cshtml       # Danh sách sản phẩm
├── ProductDetails/       # Chi tiết sản phẩm
├── Cart.cshtml          # Giỏ hàng
├── Checkout.cshtml      # Thanh toán
├── Orders/              # Quản lý đơn hàng
├── Search.cshtml        # Tìm kiếm
├── Vouchers/            # Quản lý voucher
├── Loyalty/             # Điểm thưởng
└── Reviews/             # Đánh giá sản phẩm
```

### 9.2. Layout chung (_Layout.cshtml)

**File:** `eCommerce.Web/Pages/Shared/_Layout.cshtml`

**Chức năng:**
- Layout chính bao bọc tất cả các trang
- Header với navigation, search bar, giỏ hàng, đăng nhập
- Footer với thông tin liên hệ
- Tích hợp SignalR cho chat real-time
- Tích hợp Dialogflow chatbot

**Các thành phần chính:**

1. **Header Navigation:**
   - Logo "NamTech"
   - Menu: Trang chủ, Sản phẩm, Đơn hàng (nếu đã đăng nhập)
   - Link Admin (nếu là Admin)
   - Search bar với autocomplete
   - Icon giỏ hàng với badge hiển thị số lượng
   - Avatar/Icon đăng nhập

2. **Search với Autocomplete:**
   - Gợi ý tìm kiếm khi gõ (debounce 300ms)
   - Gọi API `/api/Products/Suggestions`
   - Hiển thị dropdown gợi ý

3. **Footer:**
   - Thông tin về NamTech
   - Liên kết nhanh
   - Thông tin liên hệ

### 9.3. Trang chủ (Index.cshtml)

**File:** `eCommerce.Web/Pages/Index.cshtml` và `Index.cshtml.cs`

**Chức năng:**
- Hiển thị banner hero với slider
- Danh mục sản phẩm (Category cards)
- Flash sale section
- Sản phẩm theo từng danh mục (nhóm theo Category)
- Đánh giá từ khách hàng (testimonials)
- USP (Unique Selling Points) section

**Code logic (Index.cshtml.cs):**

```csharp
public async Task OnGetAsync()
{
    // Lấy 20 sản phẩm đầu tiên
    var allProducts = await _productService.GetAllProductsAsync();
    Products = allProducts.Take(20);

    // Lấy đánh giá đã được duyệt, phân trang
    var reviewsQuery = _context.Reviews
        .Where(r => r.Status == "Approved")
        .OrderByDescending(r => r.CreatedDate);
    
    TotalReviewsCount = await reviewsQuery.CountAsync();
    var reviews = await reviewsQuery
        .Skip((PageNumber - 1) * PageSize)
        .Take(PageSize)
        .ToListAsync();
}
```

**Tính năng đặc biệt:**
- Phân trang đánh giá bằng AJAX (không reload trang)
- Nhóm sản phẩm theo Category để hiển thị
- Hiển thị trạng thái tồn kho (còn hàng, sắp hết, hết hàng)

### 9.4. Danh sách sản phẩm (Products.cshtml)

**File:** `eCommerce.Web/Pages/Products.cshtml` và `Products.cshtml.cs`

**Chức năng:**
- Hiển thị danh sách sản phẩm với bộ lọc
- Sidebar filter với nhiều tiêu chí
- Sắp xếp sản phẩm

**Bộ lọc hỗ trợ:**
- **CategoryId**: Lọc theo danh mục
- **BrandId**: Lọc theo thương hiệu
- **Color**: Lọc theo màu sắc
- **Size**: Lọc theo kích thước
- **MinPrice/MaxPrice**: Lọc theo khoảng giá
- **SortBy**: Sắp xếp (phổ biến, đánh giá, giá tăng/giảm)

**Code logic:**

```csharp
public async Task OnGetAsync()
{
    // Gọi repository với các filter
    Products = await _productRepo.GetFilteredAsync(
        CategoryId, BrandId, Color, Size, 
        MinPrice, MaxPrice, SortBy
    );
    
    // Load dữ liệu cho dropdown filter
    var brands = await _brandRepo.GetAllAsync();
    BrandList = new SelectList(brands, "Id", "Name", BrandId);
    ColorList = await _productRepo.GetUniqueColorsAsync();
    SizeList = await _productRepo.GetUniqueSizesAsync();
}
```

### 9.5. Chi tiết sản phẩm (ProductDetails/Detail.cshtml)

**File:** `eCommerce.Web/Pages/ProductDetails/Detail.cshtml`

**Chức năng:**
- Hiển thị thông tin chi tiết sản phẩm
- Hình ảnh sản phẩm
- Giá, mô tả, thông số kỹ thuật
- Đánh giá và bình luận
- Nút "Thêm vào giỏ hàng"
- Chat với người bán (SignalR)

**Tính năng Chat:**
- Popup chat giống Facebook Messenger
- Real-time messaging với SignalR
- Upload và gửi ảnh trong chat
- Badge hiển thị số tin nhắn chưa đọc
- Thông báo browser khi có tin nhắn mới

**Code chat (JavaScript):**

```javascript
// Kết nối SignalR Hub
connection = new signalR.HubConnectionBuilder()
    .withUrl("/chatHub")
    .withAutomaticReconnect()
    .build();

// Gửi tin nhắn
await connection.invoke("SendMessage", productId, content, imageUrl);

// Nhận tin nhắn
connection.on("ReceiveMessage", function(message) {
    appendMessage(message);
});
```

### 9.6. Giỏ hàng (Cart.cshtml)

**File:** `eCommerce.Web/Pages/Cart.cshtml` và `Cart.cshtml.cs`

**Chức năng:**
- Hiển thị danh sách sản phẩm trong giỏ
- Cập nhật số lượng
- Xóa sản phẩm
- Áp dụng voucher
- Tính tổng tiền (tạm tính, giảm giá, tổng cộng)

**Code logic chính:**

```csharp
public async Task OnGetAsync()
{
    // Lấy giỏ hàng từ Session/Cookie
    Items = await _cartService.GetCartAsync();
    SubTotal = Items.Sum(i => i.Price * i.Quantity);
    
    // Load voucher của user (nếu đã đăng nhập)
    if (User.Identity?.IsAuthenticated == true)
    {
        var userId = User.FindFirstValue(ClaimTypes.NameIdentifier);
        
        // Lọc voucher theo vùng của user
        var userRegion = Request.Cookies["region"] ?? "Toàn quốc";
        var dbUser = await _context.Users.FirstOrDefaultAsync(u => u.Id == userId);
        if (dbUser != null && !string.IsNullOrEmpty(dbUser.Vung))
            userRegion = dbUser.Vung;
        
        // Load và lọc voucher
        UserVouchers = await _context.UserVouchers
            .Include(uv => uv.Voucher)
            .Where(uv => uv.UserId == userId 
                && !uv.IsUsed 
                && uv.Voucher.IsActive
                && uv.Voucher.ExpiryDate > DateTime.Now)
            .ToListAsync();
    }
    
    // Tính discount nếu có voucher được áp dụng
    var appliedId = HttpContext.Session.GetInt32("AppliedUserVoucherId");
    if (appliedId.HasValue)
    {
        var userVoucher = UserVouchers.FirstOrDefault(uv => uv.Id == appliedId.Value);
        if (userVoucher != null)
            Discount = CalculateDiscount(userVoucher.Voucher, SubTotal);
    }
    
    Total = SubTotal - Discount;
}
```

**Tính năng đặc biệt:**
- Cập nhật số lượng bằng AJAX (không reload trang)
- Validate voucher theo vùng địa lý
- Validate đơn hàng tối thiểu để dùng voucher
- Hỗ trợ cả giảm % và giảm số tiền cố định

### 9.7. Thanh toán (Checkout.cshtml)

**File:** `eCommerce.Web/Pages/Checkout.cshtml`

**Chức năng:**
- Form nhập thông tin giao hàng
- Chọn phương thức vận chuyển
- Chọn phương thức thanh toán
- Sử dụng điểm thưởng (Loyalty Points)
- Tích hợp Google Maps để chọn địa chỉ
- Tích hợp VNPay

**Các phương thức thanh toán:**
1. **Thẻ (Card)**: Nhập thông tin thẻ (số thẻ, CVC, ngày hết hạn)
2. **VNPay**: Chuyển hướng đến cổng thanh toán VNPay
3. **COD**: Thanh toán khi nhận hàng

**Tính năng điểm thưởng:**
- Quy đổi: 50 điểm = 1,000₫
- Validate số điểm phải là bội số của 50
- Cập nhật tổng tiền real-time khi áp dụng điểm

**Code tính điểm:**

```javascript
applyBtn.addEventListener('click', function() {
    const points = parseInt(pointsInput.value) || 0;
    
    // Validate
    if (points % 50 !== 0) {
        pointsError.textContent = 'Số điểm phải là bội số của 50';
        return;
    }
    
    // Calculate discount
    const pointsDiscount = (points / 50) * 1000;
    const newTotal = subTotal - discount - pointsDiscount + shippingFee;
    
    // Update summary display
    updateSummary(points, pointsDiscount, newTotal);
});
```

**Tích hợp Google Maps:**
- Sử dụng Leaflet (thư viện bản đồ miễn phí)
- Cho phép chọn vị trí trên bản đồ
- Tự động điền địa chỉ từ vị trí đã chọn
- Nút "Dùng vị trí của tôi" để lấy GPS

### 9.8. Quản lý đơn hàng (Orders/Index.cshtml)

**File:** `eCommerce.Web/Pages/Orders/Index.cshtml`

**Chức năng:**
- Hiển thị lịch sử đơn hàng của khách hàng
- Lọc theo trạng thái (Đang chờ, Đang xử lý, Đang giao hàng, Hoàn tất, Đã hủy)
- Phân trang
- Các hành động theo trạng thái:
  - **Đang chờ**: Thay đổi địa chỉ, Hủy đơn hàng
  - **Đang giao hàng**: Xác nhận đã nhận hàng
  - **Hoàn tất**: Mua lại, Đánh giá sản phẩm

**Hiển thị thông tin:**
- Mã đơn hàng, ngày đặt
- Trạng thái đơn hàng và thanh toán (badge màu)
- Địa chỉ giao hàng
- Danh sách sản phẩm trong đơn
- Tổng tiền

### 9.9. Tìm kiếm (Search.cshtml)

**File:** `eCommerce.Web/Pages/Search.cshtml`

**Chức năng:**
- Tìm kiếm sản phẩm theo từ khóa
- Hiển thị kết quả tìm kiếm chính xác
- Hiển thị sản phẩm liên quan (related products)
- Highlight từ khóa trong kết quả

**Logic tìm kiếm:**
- Tìm trong tên sản phẩm, mô tả
- Sắp xếp theo độ liên quan
- Phân biệt sản phẩm chính xác (highlight) và sản phẩm liên quan

### 9.10. Các trang phụ khác

**Vouchers/Index.cshtml:**
- Hiển thị danh sách voucher khách hàng đã lưu
- Lưu voucher mới từ mã code
- Xem thông tin voucher (giảm giá, hạn sử dụng, điều kiện)

**Loyalty/Index.cshtml:**
- Xem số điểm thưởng hiện có
- Lịch sử tích điểm và đổi điểm
- Quy đổi điểm thành tiền

**Reviews/Create.cshtml:**
- Form tạo đánh giá sản phẩm
- Chọn số sao (1-5)
- Viết bình luận
- Chỉ cho phép đánh giá sau khi mua hàng

**Help/ (Payment, Shipping, Warranty, Return):**
- Trang hỗ trợ khách hàng
- Hướng dẫn thanh toán, vận chuyển, bảo hành, đổi trả

### 9.11. Component dùng chung

**\_ProductCard.cshtml:**
- Component hiển thị card sản phẩm
- Dùng lại ở nhiều trang (Index, Products, Search)
- Hiển thị: hình ảnh, tên, giá, trạng thái tồn kho, nút thêm vào giỏ

**\_LoginPartial.cshtml:**
- Partial view hiển thị thông tin đăng nhập
- Avatar/Icon người dùng
- Nút đăng xuất

### 9.12. JavaScript và tương tác

**cart.js:**
- Xử lý thêm sản phẩm vào giỏ bằng AJAX
- Cập nhật số lượng giỏ hàng trên header
- Không reload trang khi thêm vào giỏ

**product-interactions.js:**
- Xử lý tương tác với sản phẩm
- Quick view, so sánh sản phẩm

**checkout.js:**
- Xử lý form thanh toán
- Tích hợp Google Maps
- Validate form
- Xử lý VNPay redirect

**push-subscribe.js:**
- Đăng ký nhận thông báo đẩy (Push Notifications)
- Sử dụng Web Push API

### 9.13. CSS và Styling

**site.css:**
- Stylesheet chính cho toàn bộ website
- Responsive design
- Modern UI với gradient, shadow, animation

**cart.css:**
- Stylesheet riêng cho trang giỏ hàng
- Styling cho bảng giỏ hàng, voucher box

**admin.css:**
- Stylesheet cho trang admin (nằm trong Areas/Admin)

### 9.14. Tổng kết giao diện khách hàng

**Điểm mạnh:**
- ✅ Giao diện hiện đại, responsive
- ✅ Trải nghiệm người dùng tốt (AJAX, không reload)
- ✅ Tích hợp nhiều tính năng (chat, map, voucher, điểm thưởng)
- ✅ Bảo mật tốt (validate form, authentication)
- ✅ Performance tốt (lazy loading, caching)

**Luồng mua hàng:**
1. Xem sản phẩm (Index/Products) → 
2. Xem chi tiết (ProductDetails) → 
3. Thêm vào giỏ (Cart) → 
4. Áp dụng voucher → 
5. Thanh toán (Checkout) → 
6. Xem đơn hàng (Orders) → 
7. Đánh giá (Reviews)

---

## 10. KẾT LUẬN

Dự án được xây dựng với:
- **Kiến trúc rõ ràng**: Phân lớp giúp dễ bảo trì và mở rộng
- **Best Practices**: Repository Pattern, Dependency Injection, Separation of Concerns
- **Tính năng đầy đủ**: Từ quản lý sản phẩm đến thanh toán, chat, voucher, điểm thưởng
- **Bảo mật**: Authentication, Authorization, Hash cho thanh toán
- **Performance**: Eager Loading, AsNoTracking, Session/Cookie caching

---

## 7. GIAO DIỆN ADMIN - QUẢN TRỊ HỆ THỐNG

### 7.1. Tổng quan về Admin Area

**Cấu trúc:**
- Sử dụng **ASP.NET Core Areas** để tách biệt admin và user interface
- Đường dẫn: `/Areas/Admin/Pages/`
- Tất cả trang admin yêu cầu quyền **Admin** thông qua `[Authorize(Roles = "Admin")]`

**File:** `eCommerce.Web/Areas/Admin/Pages/Index.cshtml.cs`

```csharp
public class IndexModel : PageModel
{
    private readonly IProductRepository _productRepo;

    public IndexModel(IProductRepository productRepo)
    {
        _productRepo = productRepo;
    }

    public IEnumerable<Product> Products { get; set; } = new List<Product>();

    public async Task OnGetAsync()
    {
        Products = await _productRepo.GetAllAsync();
    }
}
```

**Giải thích:**
- Trang chủ admin hiển thị danh sách tất cả sản phẩm
- Sử dụng Repository Pattern để truy cập dữ liệu
- Đơn giản, tập trung vào việc hiển thị dữ liệu

---

### 7.2. Quản lý Sản phẩm

#### 7.2.1. Thêm sản phẩm mới

**File:** `eCommerce.Web/Areas/Admin/Pages/AddProduct.cshtml.cs`

```csharp
public class AddProductModel : PageModel
{
    private readonly IProductRepository _productRepo;
    private readonly ICategoryRepository _categoryRepo;
    private readonly IBrandRepository _brandRepo;
    private readonly IWebHostEnvironment _webHostEnvironment;

    [BindProperty]
    public Product Product { get; set; } = new();

    [BindProperty]
    [Required(ErrorMessage = "Ảnh sản phẩm là bắt buộc")]
    public IFormFile UploadedImage { get; set; }

    // Danh sách thông số kỹ thuật (dynamic)
    [BindProperty]
    public List<string> SpecKeys { get; set; } = new();

    [BindProperty]
    public List<string> SpecValues { get; set; } = new();

    public IEnumerable<SelectListItem> CategoryList { get; set; }
    public IEnumerable<SelectListItem> BrandList { get; set; }

    public async Task<IActionResult> OnPostAsync()
    {
        if (!ModelState.IsValid)
        {
            await LoadDropdownLists();
            return Page();
        }

        // 1. Xử lý thông số kỹ thuật (Specifications)
        if (SpecKeys != null && SpecValues != null)
        {
            for (int i = 0; i < SpecKeys.Count; i++)
            {
                if (i < SpecValues.Count && 
                    !string.IsNullOrEmpty(SpecKeys[i]) && 
                    !string.IsNullOrEmpty(SpecValues[i]))
                {
                    Product.Specifications[SpecKeys[i]] = SpecValues[i];
                }
            }
        }

        // 2. Xử lý upload ảnh
        if (UploadedImage != null)
        {
            string uniqueFileName = Guid.NewGuid().ToString() + "_" + UploadedImage.FileName;
            string uploadsFolder = Path.Combine(
                _webHostEnvironment.WebRootPath, "images", "products");
            string filePath = Path.Combine(uploadsFolder, uniqueFileName);

            Directory.CreateDirectory(uploadsFolder);

            using (var fileStream = new FileStream(filePath, FileMode.Create))
            {
                await UploadedImage.CopyToAsync(fileStream);
            }
            Product.ImageUrl = "/images/products/" + uniqueFileName;
        }

        // 3. Lưu vào database
        await _productRepo.AddAsync(Product);

        TempData["success"] = "Đã thêm sản phẩm thành công!";
        return RedirectToPage("./Index");
    }
}
```

**Giải thích:**
- **File Upload**: Sử dụng `IFormFile` để nhận file ảnh từ form
- **Unique Filename**: Dùng `Guid` để tránh trùng tên file
- **Dynamic Specifications**: Cho phép thêm nhiều thông số kỹ thuật động (RAM, ROM, Camera, v.v.)
- **Validation**: Kiểm tra ModelState trước khi lưu
- **TempData**: Dùng để hiển thị thông báo thành công

#### 7.2.2. Chỉnh sửa sản phẩm

**File:** `eCommerce.Web/Areas/Admin/Pages/EditProduct.cshtml.cs`

```csharp
public class EditProductModel : PageModel
{
    // ... dependencies ...

    [BindProperty]
    public Product Product { get; set; } = new();

    [BindProperty]
    public IFormFile? UploadedImage { get; set; } // Cho phép null

    [BindProperty]
    public List<string> SpecKeys { get; set; } = new();

    [BindProperty]
    public List<string> SpecValues { get; set; } = new();

    public string ExistingImageUrl { get; set; }

    // GET: Load sản phẩm để chỉnh sửa
    public async Task<IActionResult> OnGetAsync(int id)
    {
        Product = await _productRepo.GetByIdAsync(id);
        if (Product == null) return NotFound();

        await LoadDropdownLists();
        ExistingImageUrl = Product.ImageUrl;

        // Load Specifications vào 2 list để hiển thị trên form
        if (Product.Specifications != null && Product.Specifications.Count > 0)
        {
            SpecKeys = Product.Specifications.Keys.ToList();
            SpecValues = Product.Specifications.Values.ToList();
        }

        return Page();
    }

    // POST: Lưu thay đổi
    public async Task<IActionResult> OnPostAsync(int id)
    {
        await LoadDropdownLists();

        // Lấy sản phẩm gốc từ DB
        var productToUpdate = await _productRepo.GetByIdAsync(id);
        if (productToUpdate == null) return NotFound();

        // Xử lý ảnh mới (nếu có)
        if (UploadedImage != null)
        {
            string uniqueFileName = Guid.NewGuid().ToString() + "_" + UploadedImage.FileName;
            string uploadsFolder = Path.Combine(
                _webHostEnvironment.WebRootPath, "images", "products");
            string filePath = Path.Combine(uploadsFolder, uniqueFileName);

            Directory.CreateDirectory(uploadsFolder);
            using (var fileStream = new FileStream(filePath, FileMode.Create))
            {
                await UploadedImage.CopyToAsync(fileStream);
            }
            productToUpdate.ImageUrl = "/images/products/" + uniqueFileName;
        }
        // Nếu không upload ảnh mới, giữ nguyên ảnh cũ

        // Cập nhật các trường từ form
        if (await TryUpdateModelAsync<Product>(
            productToUpdate,
            "Product",
            p => p.Name, p => p.Description, p => p.Price, 
            p => p.StockQuantity, p => p.CategoryId, p => p.BrandId, 
            p => p.Color, p => p.Size))
        {
            // Xóa Specifications cũ và thêm mới
            productToUpdate.Specifications.Clear();
            if (SpecKeys != null && SpecValues != null)
            {
                for (int i = 0; i < SpecKeys.Count; i++)
                {
                    if (i < SpecValues.Count && 
                        !string.IsNullOrEmpty(SpecKeys[i]) && 
                        !string.IsNullOrEmpty(SpecValues[i]))
                    {
                        productToUpdate.Specifications[SpecKeys[i]] = SpecValues[i];
                    }
                }
            }

            await _productRepo.UpdateAsync(productToUpdate);
            TempData["success"] = "Đã cập nhật sản phẩm thành công!";
            return RedirectToPage("./Index");
        }

        return Page();
    }
}
```

**Giải thích:**
- **TryUpdateModelAsync**: Cập nhật an toàn các trường được chỉ định, tránh over-posting
- **Optional Image Upload**: Cho phép giữ nguyên ảnh cũ nếu không upload mới
- **Specifications Update**: Xóa cũ và thêm mới để đảm bảo đồng bộ

#### 7.2.3. Xóa sản phẩm

**File:** `eCommerce.Web/Areas/Admin/Pages/DeleteProduct.cshtml.cs`

```csharp
public class DeleteProductModel : PageModel
{
    private readonly IProductRepository _productRepo;

    public Product Product { get; set; }

    public async Task<IActionResult> OnGetAsync(int id)
    {
        Product = await _productRepo.GetByIdAsync(id);
        if (Product == null) return NotFound();
        return Page();
    }

    public async Task<IActionResult> OnPostAsync(int id)
    {
        await _productRepo.DeleteAsync(id);
        TempData["success"] = "Đã xóa sản phẩm thành công!";
        return RedirectToPage("./Index");
    }
}
```

**Giải thích:**
- Xác nhận trước khi xóa (hiển thị thông tin sản phẩm)
- Xóa đơn giản thông qua Repository

---

### 7.3. Quản lý Đơn hàng

#### 7.3.1. Danh sách đơn hàng

**File:** `eCommerce.Web/Areas/Admin/Pages/Orders/Index.cshtml.cs`

```csharp
public class IndexModel : PageModel
{
    private readonly IOrderRepository _orderRepo;

    public IEnumerable<Order> Orders { get; set; } = new List<Order>();

    public async Task OnGetAsync()
    {
        // Lấy tất cả đơn hàng kèm thông tin khách hàng
        Orders = await _orderRepo.GetAllForAdminAsync();
    }
}
```

**Giải thích:**
- Hiển thị tất cả đơn hàng trong hệ thống
- Repository method `GetAllForAdminAsync()` có thể include thông tin Customer

#### 7.3.2. Chi tiết và xử lý đơn hàng

**File:** `eCommerce.Web/Areas/Admin/Pages/Orders/Details.cshtml.cs`

```csharp
public class DetailsModel : PageModel
{
    private readonly IOrderRepository _orderRepo;
    private readonly IOrderService _orderService;
    private readonly INotificationQueue _notificationQueue;

    public Order? Order { get; set; }

    public async Task<IActionResult> OnGetAsync(int id)
    {
        Order = await _orderRepo.GetDetailsByIdForAdminAsync(id);
        if (Order == null)
        {
            TempData["error"] = "Không tìm thấy đơn hàng.";
            return RedirectToPage("./Index");
        }
        return Page();
    }

    // Xác nhận đơn hàng (chuyển sang "Đang xử lý")
    public async Task<IActionResult> OnPostConfirmAsync(int id)
    {
        await _orderService.UpdateStatusAsync(id, "Đang xử lý");

        var order = await _orderRepo.GetDetailsByIdForAdminAsync(id);
        if (order != null)
        {
            // Gửi thông báo cho khách hàng
            var msg = new NotificationMessage
            {
                UserId = order.UserId ?? string.Empty,
                Title = "Đơn hàng đang được xử lý",
                Body = $"Đơn #{order.Id} đang được xử lý.",
                Url = $"/Orders/Details/{order.Id}",
                EmailTo = order.Customer?.Email,
                EmailSubject = $"Đơn hàng #{order.Id} - Đang Xử Lý",
                EmailBody = $"Xin chào {order.ShippingName},<br/>Đơn hàng #{order.Id} đã được xác nhận."
            };
            _notificationQueue.Enqueue(msg);
        }

        TempData["success"] = "Đã xác nhận đơn hàng.";
        return RedirectToPage("./Details", new { id });
    }

    // Bắt đầu giao hàng
    public async Task<IActionResult> OnPostShipAsync(int id)
    {
        await _orderService.UpdateStatusAsync(id, "Đang giao hàng");

        var order = await _orderRepo.GetDetailsByIdForAdminAsync(id);
        if (order != null)
        {
            var msg = new NotificationMessage
            {
                UserId = order.UserId ?? string.Empty,
                Title = "Đơn hàng đang giao",
                Body = $"Đơn #{order.Id} đang được giao.",
                EmailTo = order.Customer?.Email,
                EmailSubject = $"Đơn hàng #{order.Id} - Đang Giao"
            };
            _notificationQueue.Enqueue(msg);
        }

        TempData["success"] = "Đã cập nhật trạng thái 'Đang giao hàng'.";
        return RedirectToPage("./Details", new { id });
    }

    // Hoàn thành đơn hàng
    public async Task<IActionResult> OnPostCompleteAsync(int id)
    {
        var order = await _orderRepo.GetDetailsByIdForAdminAsync(id);
        if (order == null)
        {
            TempData["error"] = "Không tìm thấy đơn hàng.";
            return RedirectToPage("./Index");
        }

        // Xử lý đặc biệt cho COD: cập nhật cả PaymentStatus
        if (string.Equals(order.PaymentMethod, "cod", StringComparison.OrdinalIgnoreCase))
        {
            // COD: Admin xác nhận hoàn thành = đã nhận tiền
            await _orderRepo.UpdatePaymentStateAsync(
                id, "Hoàn thành", "Đã thanh toán", DateTime.UtcNow);
        }
        else
        {
            // Đã thanh toán online, chỉ cập nhật status
            await _orderService.UpdateStatusAsync(id, "Hoàn thành");
        }

        // Gửi thông báo
        var msg = new NotificationMessage
        {
            UserId = order.UserId ?? string.Empty,
            Title = "Đơn hàng hoàn thành",
            Body = $"Đơn #{order.Id} đã được giao thành công!",
            EmailTo = order.Customer?.Email,
            EmailSubject = $"Đơn hàng #{order.Id} - Hoàn Thành"
        };
        _notificationQueue.Enqueue(msg);

        TempData["success"] = "Đã đánh dấu đơn hàng hoàn thành và tích điểm.";
        return RedirectToPage("./Details", new { id });
    }

    // Hủy đơn hàng
    public async Task<IActionResult> OnPostCancelAsync(int id)
    {
        await _orderService.UpdateStatusAsync(id, "Không được xác nhận");

        var order = await _orderRepo.GetDetailsByIdForAdminAsync(id);
        if (order != null)
        {
            var msg = new NotificationMessage
            {
                UserId = order.UserId ?? string.Empty,
                Title = "Đơn hàng bị huỷ",
                Body = $"Đơn #{order.Id} của bạn không được xác nhận.",
                EmailTo = order.Customer?.Email
            };
            _notificationQueue.Enqueue(msg);
        }

        TempData["success"] = "Đơn hàng đã bị huỷ.";
        return RedirectToPage("./Details", new { id });
    }
}
```

**Giải thích:**
- **Workflow Management**: Quản lý vòng đời đơn hàng qua các trạng thái
- **COD Special Handling**: Với COD, khi hoàn thành phải cập nhật cả PaymentStatus
- **Notification Integration**: Tự động gửi thông báo và email khi thay đổi trạng thái
- **NotificationQueue**: Sử dụng hàng đợi để xử lý thông báo bất đồng bộ

---

### 7.4. Quản lý Khách hàng

**File:** `eCommerce.Web/Areas/Admin/Pages/Customers/Index.cshtml.cs`

```csharp
public class IndexModel : PageModel
{
    private readonly UserManager<ApplicationUser> _userManager;

    public IEnumerable<ApplicationUser> Customers { get; set; } = new List<ApplicationUser>();

    public async Task OnGetAsync()
    {
        // Lấy tất cả user có Role "Customer"
        Customers = await _userManager.GetUsersInRoleAsync("Customer");
    }
}
```

**Giải thích:**
- Sử dụng **ASP.NET Core Identity** để quản lý user
- Lọc theo Role để chỉ hiển thị khách hàng
- Có thể mở rộng thêm: tìm kiếm, phân trang, xem chi tiết đơn hàng của khách

---

### 7.5. Quản lý Tồn kho

#### 7.5.1. Cảnh báo tồn kho thấp

**File:** `eCommerce.Web/Areas/Admin/Pages/Stock/LowStock.cshtml.cs`

```csharp
[Authorize(Roles = "Admin")]
public class LowStockModel : PageModel
{
    private readonly IStockService _stockService;

    public List<Product> LowStockProducts { get; set; } = new();

    public async Task OnGetAsync()
    {
        LowStockProducts = await _stockService.GetLowStockProducts();
    }
}
```

**Giải thích:**
- Hiển thị sản phẩm có tồn kho dưới `MinStockLevel`
- Giúp admin nhanh chóng phát hiện sản phẩm cần nhập thêm

#### 7.5.2. Nhập hàng vào kho

**File:** `eCommerce.Web/Areas/Admin/Pages/Stock/Import.cshtml.cs`

```csharp
[Authorize(Roles = "Admin")]
public class ImportModel : PageModel
{
    private readonly AppDbContext _context;
    private readonly IStockService _stockService;

    [BindProperty]
    [Required(ErrorMessage = "Vui lòng chọn sản phẩm")]
    public int ProductId { get; set; }

    [BindProperty]
    [Required(ErrorMessage = "Vui lòng nhập số lượng")]
    [Range(1, int.MaxValue, ErrorMessage = "Số lượng phải lớn hơn 0")]
    public int Quantity { get; set; }

    [BindProperty]
    [Required(ErrorMessage = "Vui lòng nhập lý do")]
    [StringLength(500)]
    public string Reason { get; set; } = string.Empty;

    public List<Product> Products { get; set; } = new();
    public List<Product> LowStockProducts { get; set; } = new();

    public async Task<IActionResult> OnPostAsync()
    {
        if (!ModelState.IsValid)
        {
            await LoadDataAsync();
            return Page();
        }

        try
        {
            var userName = User.Identity?.Name ?? "Admin";
            await _stockService.ImportStock(ProductId, Quantity, Reason, userName);

            var product = await _context.Products.FindAsync(ProductId);
            TempData["SuccessMessage"] = 
                $"Đã nhập {Quantity} sản phẩm '{product?.Name}' vào kho thành công!";
            
            return RedirectToPage();
        }
        catch (Exception ex)
        {
            TempData["ErrorMessage"] = $"Lỗi khi nhập hàng: {ex.Message}";
            await LoadDataAsync();
            return Page();
        }
    }

    private async Task LoadDataAsync()
    {
        Products = await _context.Products.OrderBy(p => p.Name).ToListAsync();
        LowStockProducts = await _stockService.GetLowStockProducts();
    }
}
```

**Giải thích:**
- **Stock Import**: Tăng tồn kho và ghi lại lịch sử
- **Audit Trail**: Lưu lại ai nhập, số lượng, lý do (qua `StockHistory`)
- **Error Handling**: Xử lý lỗi và hiển thị thông báo phù hợp

#### 7.5.3. Điều chỉnh tồn kho

**File:** `eCommerce.Web/Areas/Admin/Pages/Stock/Adjust.cshtml.cs`

```csharp
[Authorize(Roles = "Admin")]
public class AdjustModel : PageModel
{
    private readonly AppDbContext _context;
    private readonly IStockService _stockService;

    [BindProperty]
    [Required]
    public int ProductId { get; set; }

    [BindProperty]
    [Required]
    [Range(0, int.MaxValue)]
    public int NewQuantity { get; set; }

    [BindProperty]
    [Required]
    [StringLength(500)]
    public string Reason { get; set; } = string.Empty;

    public async Task<IActionResult> OnPostAsync()
    {
        if (!ModelState.IsValid)
        {
            await LoadDataAsync();
            return Page();
        }

        try
        {
            var product = await _context.Products.FindAsync(ProductId);
            if (product == null)
            {
                TempData["ErrorMessage"] = "Không tìm thấy sản phẩm!";
                await LoadDataAsync();
                return Page();
            }

            var oldQuantity = product.StockQuantity;
            var userName = User.Identity?.Name ?? "Admin";
            
            await _stockService.AdjustStock(ProductId, NewQuantity, Reason, userName);

            var difference = NewQuantity - oldQuantity;
            var changeText = difference > 0 
                ? $"tăng {difference}" 
                : $"giảm {Math.Abs(difference)}";
            
            TempData["SuccessMessage"] = 
                $"Đã điều chỉnh tồn kho '{product.Name}' từ {oldQuantity} → {NewQuantity} ({changeText})";
            
            return RedirectToPage();
        }
        catch (Exception ex)
        {
            TempData["ErrorMessage"] = $"Lỗi khi điều chỉnh: {ex.Message}";
            await LoadDataAsync();
            return Page();
        }
    }
}
```

**Giải thích:**
- **Stock Adjustment**: Đặt tồn kho về một giá trị cụ thể (khác với Import là tăng)
- **History Tracking**: Ghi lại thay đổi trong `StockHistory`
- **User Feedback**: Hiển thị rõ ràng số lượng cũ → mới

---

### 7.6. Quản lý Voucher

#### 7.6.1. Tạo voucher mới

**File:** `eCommerce.Web/Areas/Admin/Pages/Vouchers/Create.cshtml.cs`

```csharp
public class CreateModel : PageModel
{
    private readonly AppDbContext _context;
    private readonly INotificationQueue _queue;

    [BindProperty]
    public Voucher Voucher { get; set; } = new Voucher();

    [BindProperty]
    [Display(Name = "Gửi thông báo (Push Notification) cho tất cả khách hàng?")]
    public bool SendPushNotification { get; set; } = true;

    public IActionResult OnGet()
    {
        // Khởi tạo giá trị mặc định
        Voucher.StartDate = DateTime.Today;
        Voucher.ExpiryDate = DateTime.Today.AddDays(7);
        Voucher.IsActive = true;
        Voucher.MaxUsage = 100;
        Voucher.MaxUsagePerUser = 1;
        return Page();
    }

    public async Task<IActionResult> OnPostAsync()
    {
        if (!ModelState.IsValid) return Page();

        // 1. Kiểm tra trùng mã Code
        if (await _context.Vouchers.AnyAsync(v => v.Code == Voucher.Code))
        {
            ModelState.AddModelError("Voucher.Code", "Mã voucher này đã tồn tại.");
            return Page();
        }

        // 2. Lưu voucher vào database
        _context.Vouchers.Add(Voucher);
        await _context.SaveChangesAsync();

        // 3. Gửi thông báo hàng loạt (nếu được chọn)
        if (SendPushNotification)
        {
            // Lấy danh sách subscription kèm Vung của user
            var subsWithRegion = await _context.UserPushSubscriptions
                .Join(_context.Users, s => s.UserId, u => u.Id, 
                    (s, u) => new { s.UserId, Vung = u.Vung })
                .ToListAsync();

            if (subsWithRegion.Any())
            {
                var voucherVung = Voucher.Vung?.Trim();
                var notifyAll = string.IsNullOrEmpty(voucherVung) || 
                    voucherVung.Equals("Toàn quốc", StringComparison.OrdinalIgnoreCase);

                foreach (var entry in subsWithRegion)
                {
                    // Lọc theo vùng nếu voucher có giới hạn vùng
                    if (!notifyAll)
                    {
                        var userVung = entry.Vung?.Trim();
                        if (string.IsNullOrEmpty(userVung)) continue;

                        var voucherRegions = voucherVung.Split(',')
                            .Select(s => s.Trim()).ToList();
                        var userRegions = userVung.Split(',')
                            .Select(s => s.Trim()).ToList();

                        var intersects = voucherRegions.Any(vr => 
                            userRegions.Any(ur => 
                                string.Equals(vr, ur, StringComparison.OrdinalIgnoreCase)));
                        if (!intersects) continue;
                    }

                    // Tạo thông báo
                    var discountText = Voucher.DiscountPercent.HasValue 
                        ? $"{Voucher.DiscountPercent}%" 
                        : $"{Voucher.DiscountAmount:N0}đ";

                    var msg = new NotificationMessage
                    {
                        UserId = entry.UserId,
                        Title = $"🎁 Mã mới: {Voucher.Code}",
                        Body = $"{Voucher.Description}. Giảm {discountText}. HSD: {Voucher.ExpiryDate:dd/MM}.",
                        Url = "/Vouchers",
                        EnqueuedAt = DateTime.UtcNow
                    };

                    _queue.Enqueue(msg);
                }
            }
        }

        TempData["success"] = "Tạo voucher thành công!";
        return RedirectToPage("./Index");
    }
}
```

**Giải thích:**
- **Voucher Validation**: Kiểm tra trùng mã trước khi lưu
- **Bulk Notification**: Gửi thông báo cho tất cả user phù hợp
- **Region Filtering**: Lọc user theo vùng nếu voucher có giới hạn vùng
- **NotificationQueue**: Sử dụng hàng đợi để xử lý thông báo không đồng bộ

---

### 7.7. Quản lý Đánh giá

**File:** `eCommerce.Web/Areas/Admin/Pages/Reviews/Index.cshtml.cs`

```csharp
[Authorize(Roles = "Admin")]
public class IndexModel : PageModel
{
    private readonly AppDbContext _context;

    public class ReviewView
    {
        public int ReviewId { get; set; }
        public int ProductId { get; set; }
        public string? ProductName { get; set; }
        public string? UserId { get; set; }
        public string? UserName { get; set; }
        public int Rating { get; set; }
        public string Comment { get; set; } = string.Empty;
        public DateTime CreatedDate { get; set; }
        public string Status { get; set; } = "Pending";
    }

    public List<ReviewView> Reviews { get; set; } = new List<ReviewView>();

    [BindProperty(SupportsGet = true)]
    public int PageNumber { get; set; } = 1;

    public int PageSize { get; set; } = 15;
    public int TotalPages { get; set; }

    [BindProperty(SupportsGet = true)]
    public int? FilterProductId { get; set; }

    [BindProperty(SupportsGet = true)]
    public string? FilterStatus { get; set; }

    public async Task OnGetAsync()
    {
        var query = _context.Reviews.AsQueryable();

        // Lọc theo sản phẩm
        if (FilterProductId.HasValue && FilterProductId.Value > 0)
        {
            query = query.Where(r => r.ProductId == FilterProductId.Value);
        }

        // Lọc theo trạng thái
        if (!string.IsNullOrEmpty(FilterStatus))
        {
            query = query.Where(r => r.Status == FilterStatus);
        }

        // Phân trang
        var totalCount = await query.CountAsync();
        TotalPages = (int)Math.Ceiling(totalCount / (double)PageSize);

        if (PageNumber < 1) PageNumber = 1;
        if (PageNumber > TotalPages) PageNumber = TotalPages == 0 ? 1 : TotalPages;

        var list = await query
            .OrderByDescending(r => r.CreatedDate)
            .Skip((PageNumber - 1) * PageSize)
            .Take(PageSize)
            .ToListAsync();

        // Load tên sản phẩm
        var productIds = list.Select(r => r.ProductId).Distinct().ToList();
        var products = await _context.Products
            .Where(p => productIds.Contains(p.Id))
            .ToDictionaryAsync(p => p.Id, p => p.Name);

        // Map sang ReviewView
        foreach (var r in list)
        {
            products.TryGetValue(r.ProductId, out var name);
            Reviews.Add(new ReviewView
            {
                ReviewId = r.ReviewId,
                ProductId = r.ProductId,
                ProductName = name ?? "(Unknown)",
                UserId = r.UserId,
                UserName = r.UserName,
                Rating = r.Rating,
                Comment = r.Comment,
                CreatedDate = r.CreatedDate,
                Status = r.Status
            });
        }
    }

    // Duyệt đánh giá
    public async Task<IActionResult> OnPostApproveAsync(int id)
    {
        var r = await _context.Reviews.FindAsync(id);
        if (r == null)
        {
            TempData["error"] = "Không tìm thấy đánh giá.";
            return Redirect(Request.Path + Request.QueryString);
        }
        r.Status = "Approved";
        await _context.SaveChangesAsync();
        TempData["success"] = "Đã duyệt đánh giá.";
        return Redirect(Request.Path + Request.QueryString);
    }

    // Từ chối đánh giá
    public async Task<IActionResult> OnPostRejectAsync(int id)
    {
        var r = await _context.Reviews.FindAsync(id);
        if (r == null)
        {
            TempData["error"] = "Không tìm thấy đánh giá.";
            return Redirect(Request.Path + Request.QueryString);
        }
        r.Status = "Rejected";
        await _context.SaveChangesAsync();
        TempData["success"] = "Đã từ chối đánh giá.";
        return Redirect(Request.Path + Request.QueryString);
    }

    // Xóa đánh giá
    public async Task<IActionResult> OnPostDeleteAsync(int id)
    {
        var r = await _context.Reviews.FindAsync(id);
        if (r == null)
        {
            TempData["error"] = "Không tìm thấy đánh giá.";
            return Redirect(Request.Path + Request.QueryString);
        }
        _context.Reviews.Remove(r);
        await _context.SaveChangesAsync();
        TempData["success"] = "Đã xóa đánh giá.";
        return Redirect(Request.Path + Request.QueryString);
    }
}
```

**Giải thích:**
- **Review Moderation**: Admin duyệt/từ chối/xóa đánh giá
- **Filtering & Pagination**: Lọc theo sản phẩm, trạng thái và phân trang
- **View Model**: Sử dụng `ReviewView` để hiển thị thông tin đầy đủ (kèm tên sản phẩm)
- **Status Management**: Quản lý trạng thái: Pending → Approved/Rejected

---

### 7.8. Báo cáo và Thống kê

**File:** `eCommerce.Web/Areas/Admin/Pages/Reports/Index.cshtml.cs`

```csharp
public class IndexModel : PageModel
{
    private readonly AppDbContext _context;
    private readonly UserManager<ApplicationUser> _userManager;

    // Các con số thống kê
    public decimal TotalRevenue { get; set; }
    public int TotalOrders { get; set; }
    public int TotalCustomers { get; set; }
    public decimal RevenueToday { get; set; }
    public int OrdersToday { get; set; }
    
    // Danh sách đơn hàng mới nhất
    public List<Order> RecentOrders { get; set; } = new();

    // Dữ liệu cho biểu đồ
    public List<string> ChartLabels { get; set; } = new();
    public List<decimal> ChartData { get; set; } = new();

    public async Task OnGetAsync()
    {
        var todayStart = DateTime.UtcNow.Date;

        // 1. Tổng doanh thu
        TotalRevenue = await _context.Orders.SumAsync(o => o.Total);

        // 2. Tổng số đơn hàng
        TotalOrders = await _context.Orders.CountAsync();

        // 3. Tổng số khách hàng
        TotalCustomers = (await _userManager.GetUsersInRoleAsync("Customer")).Count;

        // 4. Doanh thu hôm nay
        RevenueToday = await _context.Orders
            .Where(o => o.CreatedAt >= todayStart)
            .SumAsync(o => o.Total);
        
        // 5. Số đơn hàng hôm nay
        OrdersToday = await _context.Orders
            .CountAsync(o => o.CreatedAt >= todayStart);

        // 6. 5 đơn hàng gần đây nhất
        RecentOrders = await _context.Orders
            .Include(o => o.Customer)
            .OrderByDescending(o => o.CreatedAt)
            .Take(5)
            .ToListAsync();

        // 7. Biểu đồ doanh thu 7 ngày qua
        var sevenDaysAgo = DateTime.UtcNow.Date.AddDays(-6);

        var dailyRevenue = await _context.Orders
            .Where(o => o.CreatedAt >= sevenDaysAgo)
            .GroupBy(o => o.CreatedAt.Date)
            .Select(g => new
            {
                Date = g.Key,
                Total = g.Sum(o => o.Total)
            })
            .ToDictionaryAsync(r => r.Date, r => r.Total);

        // Chuẩn bị dữ liệu cho biểu đồ
        for (int i = 0; i < 7; i++)
        {
            var date = sevenDaysAgo.AddDays(i);
            ChartLabels.Add(date.ToString("dd/MM"));

            if (dailyRevenue.ContainsKey(date))
            {
                ChartData.Add(dailyRevenue[date]);
            }
            else
            {
                ChartData.Add(0);
            }
        }
    }
}
```

**Giải thích:**
- **Dashboard Metrics**: Hiển thị các chỉ số quan trọng (doanh thu, đơn hàng, khách hàng)
- **Daily Statistics**: Thống kê theo ngày để theo dõi xu hướng
- **Chart Data**: Chuẩn bị dữ liệu cho biểu đồ (có thể dùng Chart.js, Google Charts, v.v.)
- **GroupBy**: Sử dụng LINQ GroupBy để nhóm doanh thu theo ngày
- **Eager Loading**: Include Customer để tránh N+1 query

---

### 7.9. Quản lý Tin nhắn

**File:** `eCommerce.Web/Areas/Admin/Pages/Messages/Chat.cshtml.cs`

```csharp
[Authorize(Roles = "Admin")]
public class ChatModel : PageModel
{
    private readonly AppDbContext _context;

    public int ProductId { get; set; }
    public string ProductName { get; set; } = string.Empty;

    public async Task<IActionResult> OnGetAsync(int productId)
    {
        var product = await _context.Products.FindAsync(productId);
        if (product == null) return NotFound();

        ProductId = productId;
        ProductName = product.Name;
        return Page();
    }
}
```

**Giải thích:**
- Admin có thể xem và trả lời tin nhắn từ khách hàng về sản phẩm
- Tích hợp với SignalR ChatHub để chat real-time
- Phân biệt tin nhắn theo sản phẩm

---

### 7.10. Gửi Thông báo Hàng loạt

**File:** `eCommerce.Web/Areas/Admin/Pages/Notifications/Send.cshtml.cs`

```csharp
public class SendModel : PageModel
{
    private readonly AppDbContext _context;
    private readonly INotificationQueue _queue;

    [BindProperty]
    public InputModel Input { get; set; } = new InputModel();

    public class InputModel
    {
        [Required(ErrorMessage = "Vui lòng nhập tiêu đề")]
        [Display(Name = "Tiêu đề thông báo")]
        public string Title { get; set; }

        [Required(ErrorMessage = "Vui lòng nhập nội dung")]
        [Display(Name = "Nội dung ngắn")]
        public string Body { get; set; }

        [Display(Name = "Đường dẫn khi click")]
        public string Url { get; set; } = "/";
    }

    public async Task<IActionResult> OnPostAsync()
    {
        if (!ModelState.IsValid) return Page();

        // 1. Lấy danh sách tất cả User ID đã đăng ký nhận thông báo
        var subscribedUserIds = await _context.UserPushSubscriptions
            .Select(x => x.UserId)
            .Distinct()
            .ToListAsync();

        if (!subscribedUserIds.Any())
        {
            TempData["error"] = "Chưa có người dùng nào đăng ký nhận thông báo.";
            return Page();
        }

        // 2. Tạo thông báo cho từng user và đẩy vào hàng đợi
        int count = 0;
        foreach (var userId in subscribedUserIds)
        {
            var msg = new NotificationMessage
            {
                UserId = userId,
                Title = Input.Title,
                Body = Input.Body,
                Url = Input.Url,
                EnqueuedAt = DateTime.UtcNow
            };

            _queue.Enqueue(msg);
            count++;
        }

        TempData["success"] = $"Đã đẩy {count} thông báo vào hàng đợi xử lý.";
        return RedirectToPage();
    }
}
```

**Giải thích:**
- **Bulk Notification**: Gửi thông báo cho tất cả user đã đăng ký
- **NotificationQueue**: Sử dụng hàng đợi để xử lý bất đồng bộ, tránh block request
- **Push Subscription**: Chỉ gửi cho user đã đăng ký nhận thông báo (có `UserPushSubscription`)

---

### 7.11. Bảo mật Admin Area

**Authorization:**
- Tất cả trang admin sử dụng `[Authorize(Roles = "Admin")]`
- Chỉ user có role Admin mới truy cập được

**File:** `eCommerce.Web/Areas/Admin/Pages/_ViewImports.cshtml`

```csharp
@using Microsoft.AspNetCore.Authorization
@inject IAuthorizationService AuthorizationService
```

**Cấu hình trong Program.cs:**
```csharp
builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("AdminOnly", policy => policy.RequireRole("Admin"));
});
```

**Giải thích:**
- **Role-based Authorization**: Phân quyền dựa trên Role
- **Area Isolation**: Admin Area tách biệt hoàn toàn với user area
- **Security Best Practice**: Luôn kiểm tra quyền trước khi thực hiện thao tác quan trọng

---

### 7.12. Kết luận về Admin Interface

**Tính năng chính:**
- ✅ Quản lý sản phẩm (CRUD đầy đủ)
- ✅ Quản lý đơn hàng (workflow, thông báo)
- ✅ Quản lý khách hàng
- ✅ Quản lý tồn kho (nhập, điều chỉnh, cảnh báo)
- ✅ Quản lý voucher (tạo, gửi thông báo)
- ✅ Duyệt đánh giá
- ✅ Báo cáo và thống kê
- ✅ Gửi thông báo hàng loạt
- ✅ Chat với khách hàng

**Điểm mạnh:**
- **Separation of Concerns**: Tách biệt rõ ràng admin và user
- **Notification Integration**: Tích hợp thông báo tự động
- **Audit Trail**: Ghi lại lịch sử thay đổi (StockHistory)
- **User Experience**: Thông báo rõ ràng, xử lý lỗi tốt
- **Scalability**: Sử dụng Queue cho thông báo hàng loạt


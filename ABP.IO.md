# ABP.IO - Moderní platforma pro vývoj mobilních aplikací

### Bc. Adam Sucharda, 2024

---

## Základní představení

### Modulární architektura
- Modulární přístup pro flexibilní vývoj.
- Snadná integrace a rozšiřitelnost aplikací.

### Multi-platformní podpora
- Vývoj aplikací pro iOS, Android a web současně.
- Sdílení kódu napříč platformami.

### Bohatá sada nástrojů
- ABP.IO nabízí komplexní sadu vývojářských nástrojů.
- Včetně CLI, debuggeru a výkonného IDE.

---

## Architektura a struktura

### Prezentační vrstva
- Uživatelské rozhraní a komponenty pro interakci.
- Využití moderní front-end technologie.

### Aplikační vrstva
- Business logika a správa dat.
- Implementace návrhových vzorů pro efektivní zpracování.

### Datová vrstva
- Zajištění persistence dat a komunikace s databází.
- Podpora různých typů databází.

---

## Výhody využití

### Rychlý vývoj
- Předpřipravené šablony a komponenty.
- Možnost generování stránek.

### Snadná údržba
- Snadné aktualizace a rozšíření díky modularitě.
- Čistý a přehledný kód.

### Výkonnost
- Optimalizované běhové prostředí.
- Vysoký výkon, rychlé načítání a plynulý chod aplikace.

---

## Ukázka implementace demo aplikace

1. **Inicializace projektu**
   - Vygenerování základní struktury projektu:
```bash
abp new MyApp -t app
```

2. **Startup konfigurace**
```csharp
public class Startup
{
    public void ConfigureServices(IServiceCollection services)
    {
        services.AddAbp<MyAppModule>();
        services.AddControllersWithViews();
        services.AddDbContext<MyAppDbContext>(options =>
            options.UseSqlServer("YourConnectionString"));
    }

    public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
    {
        if (env.IsDevelopment())
        {
            app.UseDeveloperExceptionPage();
        }
        app.UseAbp();
        app.UseRouting();
        app.UseEndpoints(endpoints =>
        {
            endpoints.MapDefaultControllerRoute();
        });
    }
}

```
3. **Definice modelu**
```csharp
public class Product
{
    public int Id { get; set; }

    [Required]
    public string Name { get; set; }

    [Range(0, double.MaxValue)]
    public decimal Price { get; set; }

    public int CategoryId { get; set; }
    public virtual Category Category { get; set; }
}

public class Category
{
    public int Id { get; set; }

    [Required]
    public string Name { get; set; }

    public virtual ICollection<Product> Products { get; set; }
}


```

4. **Datová vrstva**
```csharp
public class MyAppDbContext : AbpDbContext<MyAppDbContext>
{
    public DbSet<Product> Products { get; set; }
    public DbSet<Category> Categories { get; set; }

    protected override void OnModelCreating(ModelBuilder builder)
    {
        base.OnModelCreating(builder);

        builder.Entity<Product>(b =>
        {
            b.ToTable("Products");
            b.HasOne(p => p.Category)
             .WithMany(c => c.Products)
             .HasForeignKey(p => p.CategoryId);
        });

        builder.Entity<Category>(b =>
        {
            b.ToTable("Categories");
        });
    }
}

```

5. **Implementace služby**
```csharp
public class ProductService : IProductService
{
    private readonly IRepository<Product> _productRepository;

    public ProductService(IRepository<Product> productRepository)
    {
        _productRepository = productRepository;
    }

    public async Task<List<Product>> GetProductsAsync(int? categoryId, int pageIndex, int pageSize)
    {
        var query = _productRepository.WhereIf(categoryId.HasValue, p => p.CategoryId == categoryId);

        return await query
            .Skip(pageIndex * pageSize)
            .Take(pageSize)
            .ToListAsync();
    }

    public async Task CreateProductAsync(Product product)
    {
        await _productRepository.InsertAsync(product);
    }
}

```

5. **Tvorba UI - Razor Page**
   - Použijte ABP.IO komponenty pro vytvoření uživatelského rozhraní.
   - Propojte s datovým modelem.
```html
<h1>Products</h1>

<div>
    <select @bind="SelectedCategoryId">
        <option value="">All Categories</option>
        @foreach (var category in Categories)
        {
            <option value="@category.Id">@category.Name</option>
        }
    </select>
</div>

<table>
    <thead>
        <tr>
            <th>Name</th>
            <th>Price</th>
            <th>Category</th>
        </tr>
    </thead>
    <tbody>
        @foreach (var product in Products)
        {
            <tr>
                <td>@product.Name</td>
                <td>@product.Price</td>
                <td>@product.Category.Name</td>
            </tr>
        }
    </tbody>
</table>

@code {
    private List<Product> Products { get; set; }
    private List<Category> Categories { get; set; }
    private int? SelectedCategoryId { get; set; }

    protected override async Task OnInitializedAsync()
    {
        Categories = await CategoryService.GetAllAsync();
        await LoadProducts();
    }

    private async Task LoadProducts()
    {
        Products = await ProductService.GetProductsAsync(SelectedCategoryId, 0, 10);
    }
}

```

---

## Licencování a distribuce

| Typ licence  | Popis                                    | Cena              |
|--------------|------------------------------------------|-------------------|
| Community    | Zdarma pro open-source projekty          | Zdarma            |
| Professional | Pro komerční využití s podporou          | Od 10 000 Kč/měsíc |
| Enterprise   | Neomezené využití, prémiová podpora      | Dle dohody        |

---

## Integrace třetích stran a rozšiřitelnost

### Databáze
- Podpora MongoDB, PostgreSQL a MySQL.

### Cloud služby
- Škálovatelnost: snadné napojení na AWS, Azure nebo Google Cloud.

### Analytika
- Podpora nástrojů jako Google Analytics nebo Firebase.

### Platební brány
- Integrace s PayPal, Stripe a dalšími.

---

## Testování a ladění v ABP.IO

- **Unit testy**: Vestavěné nástroje.
- **Integrační testy**: Frameworky pro snadnou implementaci.
- **UI testy**: Automatizované testování s využitím Selenium nebo Appium.
- **Výkonnostní testy**: Měření a optimalizace výkonu pomocí profiling nástrojů.

---

## Nasazení a správa aplikací

1. **Příprava**
   - Konfigurace prostředí a nastavení deployment skriptů.
   - Využití ABP.IO CLI pro automatizaci.

2. **Nasazení**
```bash
docker build -t project-image .
docker run -p 8080:80 project-image
```

3. **Monitoring**
   - Integrované nástroje pro logging.

4. **Aktualizace**
   - Hot-reloading pro bezproblémové aktualizace.

---

## Plány a vývoj v budoucnu

- **AI asistent**
  - Plánovaná integrace umělé inteligence pro pomoc při vývoji.
  - Automatické generování kódu a detekce chyb.

- **VR/AR podpora**
  - Rozšíření platformy o podporu vývoje pro virtuální a rozšířenou realitu.

- **Blockchain integrace**
  - Implementace nástrojů pro vývoj decentralizovaných aplikací.
  - Zvýšení bezpečnosti a transparentnosti dat.

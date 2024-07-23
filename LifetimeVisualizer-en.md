# LifetimeVisualizer class

Library facade class.

### Methods

- `public static void Start(LifetimeObserver lifetimeObserver)` - starts the console, which displays information from the implemented `lifetimeObserver`.
- `public static void Stop()` - stops output to the console.

### Example

````
using ContosoPizza.Client;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using Net.Leksi.Pocota.Client;
using Net.Leksi.Pocota.Client.UserControls;
using Net.Leksi.Util;
using Net.Leksi.WpfMarkup;

namespace WpfApp1;

static class Program
{
    [STAThread]
    public static void Main(string[] args)
    {
        HostApplicationBuilder builder = Host.CreateApplicationBuilder(args);
        builder.Services.AddPizza(baseUri: new Uri("http://localhost:5000/Pizza/"));
        builder.Services.AddPocotaWpfApp(s =>
        {
            App app = new();
            if (s.GetService<LifetimeObserver>() is LifetimeObserver lto)
            {
                app.Resources["LifetimeObserver"] = lto;
            }
            return app;
        });
        builder.Services.RemoveService(typeof(Localizer));
        builder.Services.AddSingleton<MyLocalizer>();
        builder.Services.AddSingleton<Localizer>(s => s.GetRequiredService<MyLocalizer>());
        builder.Services.RemoveService(typeof(INamesConverter));
        builder.Services.AddSingleton<INamesConverter, NamesConverter>();
        builder.Services.AddTransient<MethodWindow>();
        builder.Services.AddLifetimeObserver(lto =>
        {
            //PocotaClientWpf1
            lto.Trace<ObjectEditor>(true);
            lto.Trace<PropertyTemplateSelector>(true);
            lto.Trace<MethodWindow>();

            //WpfMarkupExtension
            lto.Trace<BindingProxy>(true);
            lto.Trace<BindingProxyMarkup>(true);
            lto.Trace<BoolExpressionConverter>(true);
            lto.Trace<ConverterProxy>(true);
            lto.Trace<DataGridManager>(true);
            lto.Trace<DataSwitch>(true);
            lto.Trace<ParameterizedResourceExtension>(true);
            lto.Trace<SortByColumn>(true);
            lto.Trace<SortByColumnArgs>(true);
            lto.Trace<SortByColumnConverter>(true);
            lto.Trace<StyleCombiner>(true);
            lto.Trace<Unsort>(true);
            lto.Trace<XamlServiceProviderCatcher>(true);
        });
        using IHost host = builder.Build();

        host.RunPocotaWpfApp(app =>
        {
            app.ShutdownMode = System.Windows.ShutdownMode.OnMainWindowClose;
            if (app.TryGetLifetimeObserver(out LifetimeObserver? lto))
            {
                LifetimeVisualizer.Start(lto!);
                Net.Leksi.WpfMarkup.NotifyInstanceCreated.InstanceCreated += (s, e) => {
                    lto!.TraceObject(s!);
                };
            }
        });
    }
}
````
- Here the `Net.Leksi.WpfMarkup` library publishes an event to create instances of its classes.
- The `ObjectEditor` classes - the `UserConttrol` extension and the `PropertyTemplateSelector` - the `DataTemplateSelector` extension cause tracing from constructors, since we have access to them in the project under test, but they are created outside of our control.
````
    public PropertyTemplateSelector() 
    {
        if (Application.Current.TryFindResource("LifetimeObserver") is LifetimeObserver lto)
        {
            lto.TraceObject(this);
        }
    }
````
- Class `MethodWindow` - the WPF window is obtained from the application service provider, so tracing for its instances starts automatically.
To check, open, hold for a few seconds and close instances of the `MethodWindow` window. We see that the numbers of objects are quite stable.

![Example](https://github.com/user-attachments/assets/e668a640-5336-4b29-85e5-a5f71c879da4)


 **Start:**([Overview](Overview))
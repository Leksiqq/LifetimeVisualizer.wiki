# Класс LifetimeVisualizer

Фасадный класс библиотеки.

### Методы

- `public static void Start(LifetimeObserver lifetimeObserver)` - запускает консоль, на которую выводится информация с внедрённого `lifetimeObserver`.
- `public static void Stop()` - останавливает вывод на консоль.

### Пример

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
- Здесь библиотека `Net.Leksi.WpfMarkup` публикует событие на создание экземпляров её классов.
- Классы `ObjectEditor` - расширение `UserConttrol` и `PropertyTemplateSelector` - расширение `DataTemplateSelector` вызывают трассировку из конструкторов, так как мы имеем к ним доступ в тестируемом проекте, но создаются они вне нашего контроля.
````
    public PropertyTemplateSelector() 
    {
        if (Application.Current.TryFindResource("LifetimeObserver") is LifetimeObserver lto)
        {
            lto.TraceObject(this);
        }
    }
````
- Класс `MethodWindow` - окно WPF  получаем из поставщика сервисов приложения, поэтому трассировка для его экземпляров запускается автоматически.
Для проверки открываем, держим несколько секунд и закрываем экземпляры окна `MethodWindow`. Видим, что количества объектов достаточно стабильны.

![Example](https://github.com/user-attachments/assets/e668a640-5336-4b29-85e5-a5f71c879da4)


 **Начало:**([Обзор](Обзор))

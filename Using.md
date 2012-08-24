When using the logging extension, you can have the logger injected in a number of ways
# Injected through the constructor
<pre class="syntax brush-csharp">
    public class CtorPropertyLoggerClass
    {
        public CtorPropertyLoggerClass( ILogger logger )
        {
            Logger = logger;
        }

        public ILogger Logger { get; private set; }
    }
</pre>

# Injected into a property
<pre class="syntax brush-csharp">
    public class PublicPropertyLoggerClass
    {
        [Inject]
        public ILogger Logger { get; set; }
    }
</pre>

# Request a logger yourself
<pre class="syntax brush-csharp">
ILoggerFactory loggerFactory = kernel.Get&lt;ILoggerFactory&gt;();
ILogger logger = loggerFactory.GetCurrentClassLogger();
ILogger logger = loggerFactory.GetLogger( MethodBase.GetCurrentMethod().DeclaringType );
ILogger logger = loggerFactory.GetLogger( GetType() );
</pre>

In order to setup logging, you just need to declare the logger in your class according to how you want it injected, and make sure you have the kernel load a new Log4NetModule or NLogModule before requesting the type instance.

<pre class="syntax brush-csharp">
    public abstract class CommonTests : ILoggingTestContext
    {
        [Fact]
        public void PublicLoggerPropertyIsInjected()
        {
            using ( var kernel = CreateKernel() )
            {
                var loggerClass = kernel.Get&lt;PublicPropertyLoggerClass&gt;();
                Assert.NotNull( loggerClass.Logger );
                Assert.Equal( typeof (PublicPropertyLoggerClass), loggerClass.Logger.Type );
                Assert.Equal( LoggerType, loggerClass.Logger.GetType() );
            }
        }

        [Fact]
        public void NonPublicLoggerPropertyIsNotInjected()
        {
            using ( var kernel = CreateKernel() )
            {
                var loggerClass = kernel.Get&lt;NonPublicPropertyLoggerClass&gt;();
                Assert.Null( loggerClass.Logger );
            }
        }

        [Fact]
        public void CtorLoggerPropertyIsInjected()
        {
            using ( var kernel = CreateKernel() )
            {
                var loggerClass = kernel.Get&lt;CtorPropertyLoggerClass&gt;();
                Assert.NotNull( loggerClass.Logger );
                Assert.Equal( typeof (CtorPropertyLoggerClass), loggerClass.Logger.Type );
                Assert.Equal( LoggerType, loggerClass.Logger.GetType() );
            }
        }

        protected virtual IKernel CreateKernel()
        {
            var settings = CreateSettings();
            return new StandardKernel( settings, new Log4NetModule(), TestModule );
        }

        protected virtual INinjectSettings CreateSettings()
        {
            var settings = new NinjectSettings();
            settings.LoadExtensions = false;
            return settings;
        }

        public abstract INinjectModule TestModule { get; }
        public abstract Type LoggerType { get; }
    }
</pre>
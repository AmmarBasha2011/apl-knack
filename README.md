Last updated: 2026-12-04

# مكتبة knack للغة APL

مكتبة knack للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `knack`.

## التثبيت

```
عمار مكتبة تحميل knack
```

أو من داخل مشروعك:

```apl
استورد knack
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `knack`، فلازم تكون متسطبة:

```
pip install knack
```

## الكلمات اللي بتضيفها

**245 عنصراً عربياً** (الدوال: 185، الثوابت: 60).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `كناك_إعداد_CLI_إعداد` | `knack.config.CLIConfig` | دالة |
| `كناك_إعداد_CLI_إعداد_احذف_خيار` | `knack.config.CLIConfig.remove_option` | دالة |
| `كناك_إعداد_CLI_إعداد_جلب` | `knack.config.CLIConfig.get` | دالة |
| `كناك_إعداد_CLI_إعداد_جيتبولين` | `knack.config.CLIConfig.getboolean` | دالة |
| `كناك_إعداد_CLI_إعداد_جيتفلوت` | `knack.config.CLIConfig.getfloat` | دالة |
| `كناك_إعداد_CLI_إعداد_جيتينت` | `knack.config.CLIConfig.getint` | دالة |
| `كناك_إعداد_CLI_إعداد_سيكتيونس` | `knack.config.CLIConfig.sections` | دالة |
| `كناك_إعداد_CLI_إعداد_ضبط_إلى_وس_لوكال_إعداد` | `knack.config.CLIConfig.set_to_use_local_config` | دالة |
| `كناك_إعداد_CLI_إعداد_ضبط_قيمة` | `knack.config.CLIConfig.set_value` | دالة |
| `كناك_إعداد_CLI_إعداد_عناصر` | `knack.config.CLIConfig.items` | دالة |
| `كناك_إعداد_CLI_إعداد_يملك_خيار` | `knack.config.CLIConfig.has_option` | دالة |
| `كناك_إعداد_CLI_إعداد_ينف_فار_اسم` | `knack.config.CLIConfig.env_var_name` | دالة |
| `كناك_إعداد_جلب_إعداد_بارسير` | `knack.config.get_config_parser` | دالة |
| `كناك_ارجومينتس_CLI_ارجومينت_نوع` | `knack.arguments.CLIArgumentType` | دالة |
| `كناك_ارجومينتس_CLI_ارجومينت_نوع_حدّث` | `knack.arguments.CLIArgumentType.update` | دالة |
| `كناك_ارجومينتس_CLI_كوماند_ارجومينت` | `knack.arguments.CLICommandArgument` | دالة |
| `كناك_ارجومينتس_ارجومينت_ريجيستري` | `knack.arguments.ArgumentRegistry` | دالة |
| `كناك_ارجومينتس_ارجومينت_ريجيستري_جلب_كلي_ارجومينت` | `knack.arguments.ArgumentRegistry.get_cli_argument` | دالة |
| `كناك_ارجومينتس_ارجومينت_ريجيستري_ريجيستير_كلي_ارجومينت` | `knack.arguments.ArgumentRegistry.register_cli_argument` | دالة |
| `كناك_ارجومينتس_ارجومينتس_كونتيكست` | `knack.arguments.ArgumentsContext` | دالة |
| `كناك_ارجومينتس_ارجومينتس_كونتيكست_ارجومينت` | `knack.arguments.ArgumentsContext.argument` | دالة |
| `كناك_ارجومينتس_ارجومينتس_كونتيكست_بوسيتيونال` | `knack.arguments.ArgumentsContext.positional` | دالة |
| `كناك_ارجومينتس_ارجومينتس_كونتيكست_ديبريكات` | `knack.arguments.ArgumentsContext.deprecate` | دالة |
| `كناك_ارجومينتس_ارجومينتس_كونتيكست_يجنور` | `knack.arguments.ArgumentsContext.ignore` | دالة |
| `كناك_ارجومينتس_ارجومينتس_كونتيكست_يكسترا` | `knack.arguments.ArgumentsContext.extra` | دالة |
| `كناك_ارجومينتس_كاس_ينسينسيتيف_قائمة` | `knack.arguments.CaseInsensitiveList` | دالة |
| `كناك_ارجومينتس_يجنور_اكتيون` | `knack.arguments.IgnoreAction` | دالة |
| `كناك_ارجومينتس_ينوم_تشويك_قائمة` | `knack.arguments.enum_choice_list` | دالة |
| `كناك_اوتبوت_اوتبوت_برودوسير` | `knack.output.OutputProducer` | دالة |
| `كناك_اوتبوت_اوتبوت_برودوسير_اوت` | `knack.output.OutputProducer.out` | دالة |
| `كناك_اوتبوت_اوتبوت_برودوسير_جلب_فورماتير` | `knack.output.OutputProducer.get_formatter` | دالة |
| `كناك_اوتبوت_اوتبوت_برودوسير_عند_جلوبال_ارجومينتس` | `knack.output.OutputProducer.on_global_arguments` | دالة |
| `كناك_اوتبوت_اوتبوت_برودوسير_هاندل_اوتبوت_ارجومينت` | `knack.output.OutputProducer.handle_output_argument` | دالة |
| `كناك_اوتبوت_فورمات_تابل` | `knack.output.format_table` | دالة |
| `كناك_اوتبوت_فورمات_تسف` | `knack.output.format_tsv` | دالة |
| `كناك_اوتبوت_فورمات_جسون` | `knack.output.format_json` | دالة |
| `كناك_اوتبوت_فورمات_جسون_كولور` | `knack.output.format_json_color` | دالة |
| `كناك_اوتبوت_فورمات_لاشيء` | `knack.output.format_none` | دالة |
| `كناك_اوتبوت_فورمات_يامل` | `knack.output.format_yaml` | دالة |
| `كناك_اوتبوت_فورمات_يامل_كولور` | `knack.output.format_yaml_color` | دالة |
| `كناك_بارسير_CLI_كوماند_بارسير` | `knack.parser.CLICommandParser` | دالة |
| `كناك_بارسير_CLI_كوماند_بارسير_إنشاء_جلوبال_بارسير` | `knack.parser.CLICommandParser.create_global_parser` | دالة |
| `كناك_بارسير_CLI_كوماند_بارسير_بارس_ارجس` | `knack.parser.CLICommandParser.parse_args` | دالة |
| `كناك_بارسير_CLI_كوماند_بارسير_حمّل_كوماند_تابل` | `knack.parser.CLICommandParser.load_command_table` | دالة |
| `كناك_بارسير_CLI_كوماند_بارسير_فاليداتيون_خطأ` | `knack.parser.CLICommandParser.validation_error` | دالة |
| `كناك_بارسير_CLI_كوماند_بارسير_فورمات_هيلب` | `knack.parser.CLICommandParser.format_help` | دالة |
| `كناك_بارسير_CLI_كوماند_بارسير_هل_جمّع` | `knack.parser.CLICommandParser.is_group` | دالة |
| `كناك_برومبتينج_برومبت` | `knack.prompting.prompt` | دالة |
| `كناك_برومبتينج_برومبت_باس` | `knack.prompting.prompt_pass` | دالة |
| `كناك_برومبتينج_برومبت_ت_ف` | `knack.prompting.prompt_t_f` | دالة |
| `كناك_برومبتينج_برومبت_تشويك_قائمة` | `knack.prompting.prompt_choice_list` | دالة |
| `كناك_برومبتينج_برومبت_صحيح` | `knack.prompting.prompt_int` | دالة |
| `كناك_برومبتينج_برومبت_ي_ن` | `knack.prompting.prompt_y_n` | دالة |
| `كناك_برومبتينج_فيريفي_هل_ا_تي` | `knack.prompting.verify_is_a_tty` | دالة |
| `كناك_برومبتينج_نو_TTY_استثناء` | `knack.prompting.NoTTYException` | دالة |
| `كناك_بريفيو_بريفيو_عنصر` | `knack.preview.PreviewItem` | دالة |
| `كناك_بريفيو_ريسولف_بريفيو_معلومات` | `knack.preview.resolve_preview_info` | دالة |
| `كناك_بريفيو_يمبليسيت_بريفيو_عنصر` | `knack.preview.ImplicitPreviewItem` | دالة |
| `كناك_تيستسدك_أساس_سيناريو_تيست` | `knack.testsdk.base.ScenarioTest` | دالة |
| `كناك_تيستسدك_أساس_سيناريو_تيست_إنشاء_عشوائي_اسم` | `knack.testsdk.base.ScenarioTest.create_random_name` | دالة |
| `كناك_تيستسدك_أساس_سيناريو_تيست_تير_دون` | `knack.testsdk.base.ScenarioTest.tearDown` | دالة |
| `كناك_تيستسدك_أساس_سيناريو_تيست_ضبط_وب` | `knack.testsdk.base.ScenarioTest.setUp` | دالة |
| `كناك_تيستسدك_أساس_ليف_تيست` | `knack.testsdk.base.LiveTest` | دالة |
| `كناك_تيستسدك_أساس_يكسيكوتيون_نتيجة` | `knack.testsdk.base.ExecutionResult` | دالة |
| `كناك_تيستسدك_أساس_يكسيكوتيون_نتيجة_اسيرت_ويث_تشيكس` | `knack.testsdk.base.ExecutionResult.assert_with_checks` | دالة |
| `كناك_تيستسدك_أساس_يكسيكوتيون_نتيجة_جلب_اوتبوت_ين_جسون` | `knack.testsdk.base.ExecutionResult.get_output_in_json` | دالة |
| `كناك_تيستسدك_أساس_ينتيجراتيون_تيست_أساس` | `knack.testsdk.base.IntegrationTestBase` | دالة |
| `كناك_تيستسدك_أساس_ينتيجراتيون_تيست_أساس_إنشاء_تيمب_دير` | `knack.testsdk.base.IntegrationTestBase.create_temp_dir` | دالة |
| `كناك_تيستسدك_أساس_ينتيجراتيون_تيست_أساس_إنشاء_تيمب_ملف` | `knack.testsdk.base.IntegrationTestBase.create_temp_file` | دالة |
| `كناك_تيستسدك_أساس_ينتيجراتيون_تيست_أساس_إنشاء_عشوائي_اسم` | `knack.testsdk.base.IntegrationTestBase.create_random_name` | دالة |
| `كناك_تيستسدك_أساس_ينتيجراتيون_تيست_أساس_اسحب_ينف` | `knack.testsdk.base.IntegrationTestBase.pop_env` | دالة |
| `كناك_تيستسدك_أساس_ينتيجراتيون_تيست_أساس_ضبط_ينف` | `knack.testsdk.base.IntegrationTestBase.set_env` | دالة |
| `كناك_تيستسدك_أساس_ينتيجراتيون_تيست_أساس_كمد` | `knack.testsdk.base.IntegrationTestBase.cmd` | دالة |
| `كناك_تيستسدك_باتشيس_باتش_وقت_نوم_ابي` | `knack.testsdk.patches.patch_time_sleep_api` | دالة |
| `كناك_تيستسدك_تشيكيرس_JMES_مسار_تشيك` | `knack.testsdk.checkers.JMESPathCheck` | دالة |
| `كناك_تيستسدك_تشيكيرس_JMES_مسار_تشيك_جريتير_ثان` | `knack.testsdk.checkers.JMESPathCheckGreaterThan` | دالة |
| `كناك_تيستسدك_تشيكيرس_JMES_مسار_تشيك_يكسيستس` | `knack.testsdk.checkers.JMESPathCheckExists` | دالة |
| `كناك_تيستسدك_تشيكيرس_لاشيء_تشيك` | `knack.testsdk.checkers.NoneCheck` | دالة |
| `كناك_تيستسدك_تشيكيرس_نص_تشيك` | `knack.testsdk.checkers.StringCheck` | دالة |
| `كناك_تيستسدك_تشيكيرس_نص_يحتوي_تشيك` | `knack.testsdk.checkers.StringContainCheck` | دالة |
| `كناك_تيستسدك_ديكوراتورس_ريكورد_فقط` | `knack.testsdk.decorators.record_only` | دالة |
| `كناك_تيستسدك_ديكوراتورس_ليف_فقط` | `knack.testsdk.decorators.live_only` | دالة |
| `كناك_تيستسدك_ريكوردينج_بروسيسورس_جينيرال_اسم_ريبلاسير` | `knack.testsdk.recording_processors.GeneralNameReplacer` | دالة |
| `كناك_تيستسدك_ريكوردينج_بروسيسورس_جينيرال_اسم_ريبلاسير_بروسيس_ريسبونس` | `knack.testsdk.recording_processors.GeneralNameReplacer.process_response` | دالة |
| `كناك_تيستسدك_ريكوردينج_بروسيسورس_جينيرال_اسم_ريبلاسير_بروسيس_ريكويست` | `knack.testsdk.recording_processors.GeneralNameReplacer.process_request` | دالة |
| `كناك_تيستسدك_ريكوردينج_بروسيسورس_جينيرال_اسم_ريبلاسير_ريجيستير_اسم_زوج` | `knack.testsdk.recording_processors.GeneralNameReplacer.register_name_pair` | دالة |
| `كناك_تيستسدك_ريكوردينج_بروسيسورس_ريكوردينج_بروسيسور` | `knack.testsdk.recording_processors.RecordingProcessor` | دالة |
| `كناك_تيستسدك_ريكوردينج_بروسيسورس_ريكوردينج_بروسيسور_بروسيس_ريسبونس` | `knack.testsdk.recording_processors.RecordingProcessor.process_response` | دالة |
| `كناك_تيستسدك_ريكوردينج_بروسيسورس_ريكوردينج_بروسيسور_بروسيس_ريكويست` | `knack.testsdk.recording_processors.RecordingProcessor.process_request` | دالة |
| `كناك_تيستسدك_ريكوردينج_بروسيسورس_ريكوردينج_بروسيسور_ريبلاك_هيدير` | `knack.testsdk.recording_processors.RecordingProcessor.replace_header` | دالة |
| `كناك_تيستسدك_ريكوردينج_بروسيسورس_ريكوردينج_بروسيسور_ريبلاك_هيدير_فن` | `knack.testsdk.recording_processors.RecordingProcessor.replace_header_fn` | دالة |
| `كناك_تيستسدك_ريكوردينج_بروسيسورس_لارج_ريسبونس_بودي_بروسيسور` | `knack.testsdk.recording_processors.LargeResponseBodyProcessor` | دالة |
| `كناك_تيستسدك_ريكوردينج_بروسيسورس_لارج_ريسبونس_بودي_بروسيسور_بروسيس_ريسبونس` | `knack.testsdk.recording_processors.LargeResponseBodyProcessor.process_response` | دالة |
| `كناك_تيستسدك_ريكوردينج_بروسيسورس_لارج_ريسبونس_بودي_ريبلاسير` | `knack.testsdk.recording_processors.LargeResponseBodyReplacer` | دالة |
| `كناك_تيستسدك_ريكوردينج_بروسيسورس_لارج_ريسبونس_بودي_ريبلاسير_بروسيس_ريسبونس` | `knack.testsdk.recording_processors.LargeResponseBodyReplacer.process_response` | دالة |
| `كناك_تيستسدك_ريكوردينج_بروسيسورس_لارج_ريكويست_بودي_بروسيسور` | `knack.testsdk.recording_processors.LargeRequestBodyProcessor` | دالة |
| `كناك_تيستسدك_ريكوردينج_بروسيسورس_لارج_ريكويست_بودي_بروسيسور_بروسيس_ريكويست` | `knack.testsdk.recording_processors.LargeRequestBodyProcessor.process_request` | دالة |
| `كناك_تيستسدك_وتيل_إنشاء_عشوائي_اسم` | `knack.testsdk.util.create_random_name` | دالة |
| `كناك_تيستسدك_وتيل_جد_ريكوردينج_دير` | `knack.testsdk.util.find_recording_dir` | دالة |
| `كناك_تيستسدك_يكسيبتيونس_JMES_مسار_تشيك_اسيرتيون_خطأ` | `knack.testsdk.exceptions.JMESPathCheckAssertionError` | دالة |
| `كناك_تيستسدك_يكسيبتيونس_كلي_تيست_خطأ` | `knack.testsdk.exceptions.CliTestError` | دالة |
| `كناك_تيستسدك_يكسيبتيونس_كلي_يكسيكوتيون_خطأ` | `knack.testsdk.exceptions.CliExecutionError` | دالة |
| `كناك_ديبريكاتيون_ديبريكاتيد` | `knack.deprecation.Deprecated` | دالة |
| `كناك_ديبريكاتيون_ديبريكاتيد_شو_ين_هيلب` | `knack.deprecation.Deprecated.show_in_help` | دالة |
| `كناك_ديبريكاتيون_ديبريكاتيد_منتهي` | `knack.deprecation.Deprecated.expired` | دالة |
| `كناك_ديبريكاتيون_ديبريكاتيد_هيدين` | `knack.deprecation.Deprecated.hidden` | دالة |
| `كناك_ديبريكاتيون_ديبريكاتيد_ينسور_جديد_ستيل_ديبريكاتيون` | `knack.deprecation.Deprecated.ensure_new_style_deprecation` | دالة |
| `كناك_ديبريكاتيون_ريسولف_ديبريكات_معلومات` | `knack.deprecation.resolve_deprecate_info` | دالة |
| `كناك_ديبريكاتيون_يمبليسيت_ديبريكاتيد` | `knack.deprecation.ImplicitDeprecated` | دالة |
| `كناك_سجل_CLI_تسجيل` | `knack.log.CLILogging` | دالة |
| `كناك_سجل_CLI_تسجيل_عند_جلوبال_ارجومينتس` | `knack.log.CLILogging.on_global_arguments` | دالة |
| `كناك_سجل_CLI_تسجيل_كونفيجور` | `knack.log.CLILogging.configure` | دالة |
| `كناك_سجل_جلب_لوجير` | `knack.log.get_logger` | دالة |
| `كناك_سجل_كلي_سجل_ليفيل` | `knack.log.CliLogLevel` | دالة |
| `كناك_فاليداتورس_افتراضي_صحيح` | `knack.validators.DefaultInt` | دالة |
| `كناك_فاليداتورس_افتراضي_نص` | `knack.validators.DefaultStr` | دالة |
| `كناك_كلي_CLI` | `knack.cli.CLI` | دالة |
| `كناك_كلي_CLI_استثناء_هاندلير` | `knack.cli.CLI.exception_handler` | دالة |
| `كناك_كلي_CLI_جلب_رونتيم_فيرسيون` | `knack.cli.CLI.get_runtime_version` | دالة |
| `كناك_كلي_CLI_جلب_كلي_فيرسيون` | `knack.cli.CLI.get_cli_version` | دالة |
| `كناك_كلي_CLI_ريجيستير_يفينت` | `knack.cli.CLI.register_event` | دالة |
| `كناك_كلي_CLI_ريس_يفينت` | `knack.cli.CLI.raise_event` | دالة |
| `كناك_كلي_CLI_شو_فيرسيون` | `knack.cli.CLI.show_version` | دالة |
| `كناك_كلي_CLI_ونريجيستير_يفينت` | `knack.cli.CLI.unregister_event` | دالة |
| `كناك_كلي_CLI_ينفوك` | `knack.cli.CLI.invoke` | دالة |
| `كناك_كوماندس_CLI_كوماند` | `knack.commands.CLICommand` | دالة |
| `كناك_كوماندس_CLI_كوماند_أضف_ارجومينت` | `knack.commands.CLICommand.add_argument` | دالة |
| `كناك_كوماندس_CLI_كوماند_حدّث_ارجومينت` | `knack.commands.CLICommand.update_argument` | دالة |
| `كناك_كوماندس_CLI_كوماند_حمّل_ارجومينتس` | `knack.commands.CLICommand.load_arguments` | دالة |
| `كناك_كوماندس_CLI_كوماند_شاولد_حمّل_ديسكريبتيون` | `knack.commands.CLICommand.should_load_description` | دالة |
| `كناك_كوماندس_CLI_كوماند_يكسيكوت` | `knack.commands.CLICommand.execute` | دالة |
| `كناك_كوماندس_CLI_كوماندس_لودير` | `knack.commands.CLICommandsLoader` | دالة |
| `كناك_كوماندس_CLI_كوماندس_لودير_إنشاء_كوماند` | `knack.commands.CLICommandsLoader.create_command` | دالة |
| `كناك_كوماندس_CLI_كوماندس_لودير_حمّل_ارجومينتس` | `knack.commands.CLICommandsLoader.load_arguments` | دالة |
| `كناك_كوماندس_CLI_كوماندس_لودير_حمّل_كوماند_تابل` | `knack.commands.CLICommandsLoader.load_command_table` | دالة |
| `كناك_كوماندس_CLI_كوماندس_لودير_ديبريكات` | `knack.commands.CLICommandsLoader.deprecate` | دالة |
| `كناك_كوماندس_كوماند_جمّع` | `knack.commands.CommandGroup` | دالة |
| `كناك_كوماندس_كوماند_جمّع_ديبريكات` | `knack.commands.CommandGroup.deprecate` | دالة |
| `كناك_كوماندس_كوماند_جمّع_كوماند` | `knack.commands.CommandGroup.command` | دالة |
| `كناك_كومبليتيون_CLI_كومبليتيون` | `knack.completion.CLICompletion` | دالة |
| `كناك_كومبليتيون_CLI_كومبليتيون_جلب_كومبليتيون_ارجس` | `knack.completion.CLICompletion.get_completion_args` | دالة |
| `كناك_كومبليتيون_CLI_كومبليتيون_ينابل_اوتوكومبليت` | `knack.completion.CLICompletion.enable_autocomplete` | دالة |
| `كناك_كومبليتيون_كاس_ينسينسيتيف_تشويسيس_كومبليتير` | `knack.completion.CaseInsensitiveChoicesCompleter` | دالة |
| `كناك_كويري_CLI_كويري` | `knack.query.CLIQuery` | دالة |
| `كناك_كويري_CLI_كويري_جميسباث_نوع` | `knack.query.CLIQuery.jmespath_type` | دالة |
| `كناك_كويري_CLI_كويري_عند_جلوبال_ارجومينتس` | `knack.query.CLIQuery.on_global_arguments` | دالة |
| `كناك_كويري_CLI_كويري_هاندل_كويري_باراميتير` | `knack.query.CLIQuery.handle_query_parameter` | دالة |
| `كناك_هيلب_CLI_هيلب` | `knack.help.CLIHelp` | دالة |
| `كناك_هيلب_CLI_هيلب_برينت_ديسكريبتيون_قائمة` | `knack.help.CLIHelp.print_description_list` | دالة |
| `كناك_هيلب_CLI_هيلب_شو_بريفاسي_ستاتيمينت` | `knack.help.CLIHelp.show_privacy_statement` | دالة |
| `كناك_هيلب_CLI_هيلب_شو_هيلب` | `knack.help.CLIHelp.show_help` | دالة |
| `كناك_هيلب_CLI_هيلب_شو_ويلكوم` | `knack.help.CLIHelp.show_welcome` | دالة |
| `كناك_هيلب_CLI_هيلب_شو_ويلكوم_ميساج` | `knack.help.CLIHelp.show_welcome_message` | دالة |
| `كناك_هيلب_ارجومينت_جمّع_ريجيستري` | `knack.help.ArgumentGroupRegistry` | دالة |
| `كناك_هيلب_ارجومينت_جمّع_ريجيستري_جلب_جمّع_بريوريتي` | `knack.help.ArgumentGroupRegistry.get_group_priority` | دالة |
| `كناك_هيلب_جمّع_هيلب_ملف` | `knack.help.GroupHelpFile` | دالة |
| `كناك_هيلب_كوماند_هيلب_ملف` | `knack.help.CommandHelpFile` | دالة |
| `كناك_هيلب_هيلب_اوثورينج_استثناء` | `knack.help.HelpAuthoringException` | دالة |
| `كناك_هيلب_هيلب_باراميتير` | `knack.help.HelpParameter` | دالة |
| `كناك_هيلب_هيلب_باراميتير_حدّث_فروم_بيانات` | `knack.help.HelpParameter.update_from_data` | دالة |
| `كناك_هيلب_هيلب_ملف` | `knack.help.HelpFile` | دالة |
| `كناك_هيلب_هيلب_ملف_حمّل` | `knack.help.HelpFile.load` | دالة |
| `كناك_هيلب_هيلب_وبجيكت` | `knack.help.HelpObject` | دالة |
| `كناك_هيلب_هيلب_يكسامبل` | `knack.help.HelpExample` | دالة |
| `كناك_وتيل_CLI_خطأ` | `knack.util.CLIError` | دالة |
| `كناك_وتيل_إلى_سناك_كاس` | `knack.util.to_snake_case` | دالة |
| `كناك_وتيل_إلى_كاميل_كاس` | `knack.util.to_camel_case` | دالة |
| `كناك_وتيل_توديكت` | `knack.util.todict` | دالة |
| `كناك_وتيل_ستاتوس_تاج` | `knack.util.StatusTag` | دالة |
| `كناك_وتيل_ستاتوس_تاج_شو_ين_هيلب` | `knack.util.StatusTag.show_in_help` | دالة |
| `كناك_وتيل_ستاتوس_تاج_هيدين` | `knack.util.StatusTag.hidden` | دالة |
| `كناك_وتيل_كتكس_نوع_خطأ` | `knack.util.CtxTypeError` | دالة |
| `كناك_وتيل_كولوريزيد_نص` | `knack.util.ColorizedString` | دالة |
| `كناك_وتيل_كوماند_نتيجة_عنصر` | `knack.util.CommandResultItem` | دالة |
| `كناك_وتيل_نورماليز_نيولينيس` | `knack.util.normalize_newlines` | دالة |
| `كناك_وتيل_هل_موديرن_تيرمينال` | `knack.util.is_modern_terminal` | دالة |
| `كناك_وتيل_ينسور_دير` | `knack.util.ensure_dir` | دالة |
| `كناك_يكسبيريمينتال_ريسولف_يكسبيريمينتال_معلومات` | `knack.experimental.resolve_experimental_info` | دالة |
| `كناك_يكسبيريمينتال_يكسبيريمينتال_عنصر` | `knack.experimental.ExperimentalItem` | دالة |
| `كناك_يكسبيريمينتال_يمبليسيت_يكسبيريمينتال_عنصر` | `knack.experimental.ImplicitExperimentalItem` | دالة |
| `كناك_ينتروسبيكتيون_خيار_ديسكريبتيونس` | `knack.introspection.option_descriptions` | دالة |
| `كناك_ينتروسبيكتيون_يكستراكت_ارجس_فروم_سيجناتور` | `knack.introspection.extract_args_from_signature` | دالة |
| `كناك_ينتروسبيكتيون_يكستراكت_فول_سوماري_فروم_سيجناتور` | `knack.introspection.extract_full_summary_from_signature` | دالة |
| `كناك_ينفوكاتيون_كوماند_ينفوكير` | `knack.invocation.CommandInvoker` | دالة |
| `كناك_ينفوكاتيون_كوماند_ينفوكير_يكسيكوت` | `knack.invocation.CommandInvoker.execute` | دالة |
| `كناك_إعداد_إعداد_FILE_ينكودينج` | `knack.config.CONFIG_FILE_ENCODING` | ثابت |
| `كناك_ارجومينتس_CLI_ارجومينت_نوع_احذف` | `knack.arguments.CLIArgumentType.REMOVE` | ثابت |
| `كناك_اوتبوت_EVENT_بارسير_جلوبال_إنشاء` | `knack.output.EVENT_PARSER_GLOBAL_CREATE` | ثابت |
| `كناك_اوتبوت_EVENT_ينفوكير_POST_PARSE_ARGS` | `knack.output.EVENT_INVOKER_POST_PARSE_ARGS` | ثابت |
| `كناك_اوتبوت_اوتبوت_برودوسير_ARG_DEST` | `knack.output.OutputProducer.ARG_DEST` | ثابت |
| `كناك_بارسير_EVENT_بارسير_جلوبال_إنشاء` | `knack.parser.EVENT_PARSER_GLOBAL_CREATE` | ثابت |
| `كناك_تيستسدك_أساس_ENV_LIVE_TEST` | `knack.testsdk.base.ENV_LIVE_TEST` | ثابت |
| `كناك_تيستسدك_أساس_ENV_SKIP_اسيرت` | `knack.testsdk.base.ENV_SKIP_ASSERT` | ثابت |
| `كناك_تيستسدك_أساس_ENV_TEST_دياجنوس` | `knack.testsdk.base.ENV_TEST_DIAGNOSE` | ثابت |
| `كناك_تيستسدك_ديكوراتورس_ENV_LIVE_TEST` | `knack.testsdk.decorators.ENV_LIVE_TEST` | ثابت |
| `كناك_تيستسدك_كونست_ENV_LIVE_TEST` | `knack.testsdk.const.ENV_LIVE_TEST` | ثابت |
| `كناك_تيستسدك_كونست_ENV_SKIP_اسيرت` | `knack.testsdk.const.ENV_SKIP_ASSERT` | ثابت |
| `كناك_تيستسدك_كونست_ENV_TEST_دياجنوس` | `knack.testsdk.const.ENV_TEST_DIAGNOSE` | ثابت |
| `كناك_ديبريكاتيون_افتراضي_ديبريكاتيد_TAG` | `knack.deprecation.DEFAULT_DEPRECATED_TAG` | ثابت |
| `كناك_سجل_CLI_تسجيل_DEBUG_FLAG` | `knack.log.CLILogging.DEBUG_FLAG` | ثابت |
| `كناك_سجل_CLI_تسجيل_ONLY_SHOW_يرورس_FLAG` | `knack.log.CLILogging.ONLY_SHOW_ERRORS_FLAG` | ثابت |
| `كناك_سجل_CLI_تسجيل_فيربوس_FLAG` | `knack.log.CLILogging.VERBOSE_FLAG` | ثابت |
| `كناك_سجل_CLI_لوجير_NAME` | `knack.log.CLI_LOGGER_NAME` | ثابت |
| `كناك_سجل_EVENT_بارسير_جلوبال_إنشاء` | `knack.log.EVENT_PARSER_GLOBAL_CREATE` | ثابت |
| `كناك_سجل_LOG_FILE_ينكودينج` | `knack.log.LOG_FILE_ENCODING` | ثابت |
| `كناك_سجل_كلي_سجل_ليفيل_DEBUG` | `knack.log.CliLogLevel.DEBUG` | ثابت |
| `كناك_سجل_كلي_سجل_ليفيل_ERROR` | `knack.log.CliLogLevel.ERROR` | ثابت |
| `كناك_سجل_كلي_سجل_ليفيل_INFO` | `knack.log.CliLogLevel.INFO` | ثابت |
| `كناك_سجل_كلي_سجل_ليفيل_كريتيكال` | `knack.log.CliLogLevel.CRITICAL` | ثابت |
| `كناك_سجل_كلي_سجل_ليفيل_وارنينج` | `knack.log.CliLogLevel.WARNING` | ثابت |
| `كناك_كلي_EVENT_CLI_POST_يكسيكوت` | `knack.cli.EVENT_CLI_POST_EXECUTE` | ثابت |
| `كناك_كلي_EVENT_CLI_PRE_يكسيكوت` | `knack.cli.EVENT_CLI_PRE_EXECUTE` | ثابت |
| `كناك_كلي_EVENT_CLI_سوكسيسفول_يكسيكوت` | `knack.cli.EVENT_CLI_SUCCESSFUL_EXECUTE` | ثابت |
| `كناك_كوماندس_EVENT_كمدلودير_LOAD_ارجومينتس` | `knack.commands.EVENT_CMDLOADER_LOAD_ARGUMENTS` | ثابت |
| `كناك_كوماندس_EVENT_كمدلودير_LOAD_كوماند_TABLE` | `knack.commands.EVENT_CMDLOADER_LOAD_COMMAND_TABLE` | ثابت |
| `كناك_كوماندس_EVENT_كوماند_كانسيليد` | `knack.commands.EVENT_COMMAND_CANCELLED` | ثابت |
| `كناك_كوماندس_بريفيو_يكسبيريمينتال_كونفليكت_ERROR` | `knack.commands.PREVIEW_EXPERIMENTAL_CONFLICT_ERROR` | ثابت |
| `كناك_كومبليتيون_ارجكومبليت_ENV_NAME` | `knack.completion.ARGCOMPLETE_ENV_NAME` | ثابت |
| `كناك_كويري_EVENT_بارسير_جلوبال_إنشاء` | `knack.query.EVENT_PARSER_GLOBAL_CREATE` | ثابت |
| `كناك_كويري_EVENT_ينفوكير_POST_PARSE_ARGS` | `knack.query.EVENT_INVOKER_POST_PARSE_ARGS` | ثابت |
| `كناك_كويري_EVENT_ينفوكير_صفّي_نتيجة` | `knack.query.EVENT_INVOKER_FILTER_RESULT` | ثابت |
| `كناك_هيلب_FIRST_LINE_بريفيكس` | `knack.help.FIRST_LINE_PREFIX` | ثابت |
| `كناك_هيلب_ريكويريد_TAG` | `knack.help.REQUIRED_TAG` | ثابت |
| `كناك_وتيل_NO_COLOR_فاريابل_NAME` | `knack.util.NO_COLOR_VARIABLE_NAME` | ثابت |
| `كناك_يفينتس_EVENT_CLI_POST_يكسيكوت` | `knack.events.EVENT_CLI_POST_EXECUTE` | ثابت |
| `كناك_يفينتس_EVENT_CLI_PRE_يكسيكوت` | `knack.events.EVENT_CLI_PRE_EXECUTE` | ثابت |
| `كناك_يفينتس_EVENT_CLI_سوكسيسفول_يكسيكوت` | `knack.events.EVENT_CLI_SUCCESSFUL_EXECUTE` | ثابت |
| `كناك_يفينتس_EVENT_بارسير_جلوبال_إنشاء` | `knack.events.EVENT_PARSER_GLOBAL_CREATE` | ثابت |
| `كناك_يفينتس_EVENT_كمدلودير_LOAD_ارجومينتس` | `knack.events.EVENT_CMDLOADER_LOAD_ARGUMENTS` | ثابت |
| `كناك_يفينتس_EVENT_كمدلودير_LOAD_كوماند_TABLE` | `knack.events.EVENT_CMDLOADER_LOAD_COMMAND_TABLE` | ثابت |
| `كناك_يفينتس_EVENT_كوماند_كانسيليد` | `knack.events.EVENT_COMMAND_CANCELLED` | ثابت |
| `كناك_يفينتس_EVENT_ينفوكير_CMD_TBL_لوديد` | `knack.events.EVENT_INVOKER_CMD_TBL_LOADED` | ثابت |
| `كناك_يفينتس_EVENT_ينفوكير_POST_CMD_TBL_إنشاء` | `knack.events.EVENT_INVOKER_POST_CMD_TBL_CREATE` | ثابت |
| `كناك_يفينتس_EVENT_ينفوكير_POST_PARSE_ARGS` | `knack.events.EVENT_INVOKER_POST_PARSE_ARGS` | ثابت |
| `كناك_يفينتس_EVENT_ينفوكير_PRE_CMD_TBL_إنشاء` | `knack.events.EVENT_INVOKER_PRE_CMD_TBL_CREATE` | ثابت |
| `كناك_يفينتس_EVENT_ينفوكير_PRE_PARSE_ARGS` | `knack.events.EVENT_INVOKER_PRE_PARSE_ARGS` | ثابت |
| `كناك_يفينتس_EVENT_ينفوكير_ترانسفورم_نتيجة` | `knack.events.EVENT_INVOKER_TRANSFORM_RESULT` | ثابت |
| `كناك_يفينتس_EVENT_ينفوكير_صفّي_نتيجة` | `knack.events.EVENT_INVOKER_FILTER_RESULT` | ثابت |
| `كناك_ينفوكاتيون_EVENT_ينفوكير_CMD_TBL_لوديد` | `knack.invocation.EVENT_INVOKER_CMD_TBL_LOADED` | ثابت |
| `كناك_ينفوكاتيون_EVENT_ينفوكير_POST_CMD_TBL_إنشاء` | `knack.invocation.EVENT_INVOKER_POST_CMD_TBL_CREATE` | ثابت |
| `كناك_ينفوكاتيون_EVENT_ينفوكير_POST_PARSE_ARGS` | `knack.invocation.EVENT_INVOKER_POST_PARSE_ARGS` | ثابت |
| `كناك_ينفوكاتيون_EVENT_ينفوكير_PRE_CMD_TBL_إنشاء` | `knack.invocation.EVENT_INVOKER_PRE_CMD_TBL_CREATE` | ثابت |
| `كناك_ينفوكاتيون_EVENT_ينفوكير_PRE_PARSE_ARGS` | `knack.invocation.EVENT_INVOKER_PRE_PARSE_ARGS` | ثابت |
| `كناك_ينفوكاتيون_EVENT_ينفوكير_ترانسفورم_نتيجة` | `knack.invocation.EVENT_INVOKER_TRANSFORM_RESULT` | ثابت |
| `كناك_ينفوكاتيون_EVENT_ينفوكير_صفّي_نتيجة` | `knack.invocation.EVENT_INVOKER_FILTER_RESULT` | ثابت |

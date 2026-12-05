# مكتبة pydap للغة APL

مكتبة pydap للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `pydap`.

## التثبيت

```
عمار مكتبة تحميل pydap
```

أو من داخل مشروعك:

```apl
استورد pydap
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `pydap`، فلازم تكون متسطبة:

```
pip install pydap
```

## الكلمات اللي بتضيفها

**228 عنصراً عربياً** (الدوال: 214، الثوابت: 14).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `بيداب_بارسيرس_بارس_بروجيكتيون` | `pydap.parsers.parse_projection` | دالة |
| `بيداب_بارسيرس_بارس_سي` | `pydap.parsers.parse_ce` | دالة |
| `بيداب_بارسيرس_بارس_سيليكتيون` | `pydap.parsers.parse_selection` | دالة |
| `بيداب_بارسيرس_بارس_هيبيرسلاب` | `pydap.parsers.parse_hyperslab` | دالة |
| `بيداب_بارسيرس_داس_DAS_بارسير` | `pydap.parsers.das.DASParser` | دالة |
| `بيداب_بارسيرس_داس_DAS_بارسير_اتريبوت` | `pydap.parsers.das.DASParser.attribute` | دالة |
| `بيداب_بارسيرس_داس_DAS_بارسير_استهلك` | `pydap.parsers.das.DASParser.consume` | دالة |
| `بيداب_بارسيرس_داس_DAS_بارسير_بارس` | `pydap.parsers.das.DASParser.parse` | دالة |
| `بيداب_بارسيرس_داس_DAS_بارسير_كونتينير` | `pydap.parsers.das.DASParser.container` | دالة |
| `بيداب_بارسيرس_داس_أضف_اتريبوتيس` | `pydap.parsers.das.add_attributes` | دالة |
| `بيداب_بارسيرس_داس_بارس_داس` | `pydap.parsers.das.parse_das` | دالة |
| `بيداب_بارسيرس_دس_DAP2_بارسير_تيبيماب` | `pydap.parsers.dds.DAP2_parser_typemap` | دالة |
| `بيداب_بارسيرس_دس_DDS_بارسير` | `pydap.parsers.dds.DDSParser` | دالة |
| `بيداب_بارسيرس_دس_DDS_بارسير_أساس` | `pydap.parsers.dds.DDSParser.base` | دالة |
| `بيداب_بارسيرس_دس_DDS_بارسير_استهلك` | `pydap.parsers.dds.DDSParser.consume` | دالة |
| `بيداب_بارسيرس_دس_DDS_بارسير_بارس` | `pydap.parsers.dds.DDSParser.parse` | دالة |
| `بيداب_بارسيرس_دس_DDS_بارسير_تسلسل` | `pydap.parsers.dds.DDSParser.sequence` | دالة |
| `بيداب_بارسيرس_دس_DDS_بارسير_جريد` | `pydap.parsers.dds.DDSParser.grid` | دالة |
| `بيداب_بارسيرس_دس_DDS_بارسير_ديكلاراتيون` | `pydap.parsers.dds.DDSParser.declaration` | دالة |
| `بيداب_بارسيرس_دس_DDS_بارسير_ديمينسيونس` | `pydap.parsers.dds.DDSParser.dimensions` | دالة |
| `بيداب_بارسيرس_دس_DDS_بارسير_ستروكتور` | `pydap.parsers.dds.DDSParser.structure` | دالة |
| `بيداب_بارسيرس_دس_دس_إلى_داتاسيت` | `pydap.parsers.dds.dds_to_dataset` | دالة |
| `بيداب_بارسيرس_دس_دومي_بيانات` | `pydap.parsers.dds.DummyData` | دالة |
| `بيداب_بارسيرس_دمر_DMRPP_بارسير` | `pydap.parsers.dmr.DMRPPParser` | دالة |
| `بيداب_بارسيرس_دمر_DMRPP_بارسير_إلى_داتاسيت` | `pydap.parsers.dmr.DMRPPParser.to_dataset` | دالة |
| `بيداب_بارسيرس_دمر_DMRPP_بارسير_بارس_داتاسيت` | `pydap.parsers.dmr.DMRPPParser.parse_dataset` | دالة |
| `بيداب_بارسيرس_دمر_DMRPP_بارسير_جد_نود_فقن` | `pydap.parsers.dmr.DMRPPParser.find_node_fqn` | دالة |
| `بيداب_بارسيرس_دمر_DMR_بارسير` | `pydap.parsers.dmr.DMRParser` | دالة |
| `بيداب_بارسيرس_دمر_DMR_بارسير_ينيت_داتاسيت` | `pydap.parsers.dmr.DMRParser.init_dataset` | دالة |
| `بيداب_بارسيرس_دمر_جلب_اتريبوتيس` | `pydap.parsers.dmr.get_attributes` | دالة |
| `بيداب_بارسيرس_دمر_جلب_اتوميك_اتر` | `pydap.parsers.dmr.get_atomic_attr` | دالة |
| `بيداب_بارسيرس_دمر_جلب_جراوبس` | `pydap.parsers.dmr.get_groups` | دالة |
| `بيداب_بارسيرس_دمر_جلب_دتيب` | `pydap.parsers.dmr.get_dtype` | دالة |
| `بيداب_بارسيرس_دمر_جلب_ديم_سيزيس` | `pydap.parsers.dmr.get_dim_sizes` | دالة |
| `بيداب_بارسيرس_دمر_جلب_ديم_ناميس` | `pydap.parsers.dmr.get_dim_names` | دالة |
| `بيداب_بارسيرس_دمر_جلب_فاريابليس` | `pydap.parsers.dmr.get_variables` | دالة |
| `بيداب_بارسيرس_دمر_جلب_مابس` | `pydap.parsers.dmr.get_maps` | دالة |
| `بيداب_بارسيرس_دمر_جلب_ناميد_ديمينسيونس` | `pydap.parsers.dmr.get_named_dimensions` | دالة |
| `بيداب_بارسيرس_دمر_داب_4_إلى_نومبي_تيبيماب` | `pydap.parsers.dmr.dap4_to_numpy_typemap` | دالة |
| `بيداب_بارسيرس_دمر_دمر_إلى_داتاسيت` | `pydap.parsers.dmr.dmr_to_dataset` | دالة |
| `بيداب_بارسيرس_دمر_دومي_بيانات` | `pydap.parsers.dmr.DummyData` | دالة |
| `بيداب_بارسيرس_سيمبل_بارسير` | `pydap.parsers.SimpleParser` | دالة |
| `بيداب_بارسيرس_سيمبل_بارسير_استهلك` | `pydap.parsers.SimpleParser.consume` | دالة |
| `بيداب_بارسيرس_سيمبل_بارسير_اطّلع` | `pydap.parsers.SimpleParser.peek` | دالة |
| `بيداب_ريسبونسيس_اسي_ASCII_ريسبونس` | `pydap.responses.ascii.ASCIIResponse` | دالة |
| `بيداب_ريسبونسيس_اسي_اسي` | `pydap.responses.ascii.ascii` | دالة |
| `بيداب_ريسبونسيس_خطأ_خطأ_ريسبونس` | `pydap.responses.error.ErrorResponse` | دالة |
| `بيداب_ريسبونسيس_داس_DAS_ريسبونس` | `pydap.responses.das.DASResponse` | دالة |
| `بيداب_ريسبونسيس_داس_بويلد_اتريبوتيس` | `pydap.responses.das.build_attributes` | دالة |
| `بيداب_ريسبونسيس_داس_جلب_نوع` | `pydap.responses.das.get_type` | دالة |
| `بيداب_ريسبونسيس_داس_داس` | `pydap.responses.das.das` | دالة |
| `بيداب_ريسبونسيس_داس_نوع_كونفيرت` | `pydap.responses.das.type_convert` | دالة |
| `بيداب_ريسبونسيس_دس_DDS_ريسبونس` | `pydap.responses.dds.DDSResponse` | دالة |
| `بيداب_ريسبونسيس_دس_دس` | `pydap.responses.dds.dds` | دالة |
| `بيداب_ريسبونسيس_دمر_DMR_ريسبونس` | `pydap.responses.dmr.DMRResponse` | دالة |
| `بيداب_ريسبونسيس_دمر_دمر` | `pydap.responses.dmr.dmr` | دالة |
| `بيداب_ريسبونسيس_دودس_DAP2_ريسبونس_دتيبيماب` | `pydap.responses.dods.DAP2_response_dtypemap` | دالة |
| `بيداب_ريسبونسيس_دودس_DODS_ريسبونس` | `pydap.responses.dods.DODSResponse` | دالة |
| `بيداب_ريسبونسيس_دودس_توسترينج_ويث_بيتيوردير` | `pydap.responses.dods.tostring_with_byteorder` | دالة |
| `بيداب_ريسبونسيس_دودس_دودس` | `pydap.responses.dods.dods` | دالة |
| `بيداب_ريسبونسيس_دودس_كالكولات_حجم` | `pydap.responses.dods.calculate_size` | دالة |
| `بيداب_ريسبونسيس_فيرسيون_فيرسيون_ريسبونس` | `pydap.responses.version.VersionResponse` | دالة |
| `بيداب_ريسبونسيس_ليب_أساس_ريسبونس` | `pydap.responses.lib.BaseResponse` | دالة |
| `بيداب_ريسبونسيس_ليب_أساس_ريسبونس_كس_وسجيورج_بارسيد_ريسبونس` | `pydap.responses.lib.BaseResponse.x_wsgiorg_parsed_response` | دالة |
| `بيداب_ريسبونسيس_ليب_حمّل_ريسبونسيس` | `pydap.responses.lib.load_responses` | دالة |
| `بيداب_ريسبونسيس_هتمل_HTML_ريسبونس` | `pydap.responses.html.HTMLResponse` | دالة |
| `بيداب_ريسبونسيس_هتمل_HTML_ريسبونس_ريديريكت` | `pydap.responses.html.HTMLResponse.redirect` | دالة |
| `بيداب_سيرفير_ديفيل_جلب_افتح_بورت` | `pydap.server.devel.get_open_port` | دالة |
| `بيداب_سيرفير_ديفيل_سل_شغّل_سيمبل_سيرفير` | `pydap.server.devel_ssl.run_simple_server` | دالة |
| `بيداب_سيرفير_ديفيل_سل_شوتدون_ابليكاتيون` | `pydap.server.devel_ssl.shutdown_application` | دالة |
| `بيداب_سيرفير_ديفيل_سل_شوتدون_سيرفير` | `pydap.server.devel_ssl.shutdown_server` | دالة |
| `بيداب_سيرفير_ديفيل_سل_لوكال_تيست_سيرفير_SSL` | `pydap.server.devel_ssl.LocalTestServerSSL` | دالة |
| `بيداب_سيرفير_ديفيل_سل_لوكال_تيست_سيرفير_SSL_بدء` | `pydap.server.devel_ssl.LocalTestServerSSL.start` | دالة |
| `بيداب_سيرفير_ديفيل_سل_لوكال_تيست_سيرفير_SSL_شوتدون` | `pydap.server.devel_ssl.LocalTestServerSSL.shutdown` | دالة |
| `بيداب_سيرفير_ديفيل_شغّل_سيرفير_ين_بروسيس` | `pydap.server.devel.run_server_in_process` | دالة |
| `بيداب_سيرفير_ديفيل_لوكال_تيست_سيرفير` | `pydap.server.devel.LocalTestServer` | دالة |
| `بيداب_سيرفير_ديفيل_لوكال_تيست_سيرفير_بدء` | `pydap.server.devel.LocalTestServer.start` | دالة |
| `بيداب_سيرفير_ديفيل_لوكال_تيست_سيرفير_بول_سيرفير` | `pydap.server.devel.LocalTestServer.poll_server` | دالة |
| `بيداب_سيرفير_ديفيل_لوكال_تيست_سيرفير_شوتدون` | `pydap.server.devel.LocalTestServer.shutdown` | دالة |
| `بيداب_كاس_جلب_كوكيس_ريس_يف_فورم_يكسيستس` | `pydap.cas.get_cookies.raise_if_form_exists` | دالة |
| `بيداب_كاس_جلب_كوكيس_ساوب_لوجين` | `pydap.cas.get_cookies.soup_login` | دالة |
| `بيداب_كاس_جلب_كوكيس_سيتوب_سيسيون` | `pydap.cas.get_cookies.setup_session` | دالة |
| `بيداب_كاس_ورس_سيتوب_سيسيون` | `pydap.cas.urs.setup_session` | دالة |
| `بيداب_كاس_يسجف_سيتوب_سيسيون` | `pydap.cas.esgf.setup_session` | دالة |
| `بيداب_كلينت_أساس_ورل_ذاكرة_مؤقتة` | `pydap.client.base_url_cache` | دالة |
| `بيداب_كلينت_إلى_نيتكدف` | `pydap.client.to_netcdf` | دالة |
| `بيداب_كلينت_إنشاء_مفتاح` | `pydap.client.create_key` | دالة |
| `بيداب_كلينت_افتح_داب_ملف` | `pydap.client.open_dap_file` | دالة |
| `بيداب_كلينت_افتح_دمر` | `pydap.client.open_dmr` | دالة |
| `بيداب_كلينت_افتح_دمر_ملف` | `pydap.client.open_dmr_file` | دالة |
| `بيداب_كلينت_افتح_دودس_ملف` | `pydap.client.open_dods_file` | دالة |
| `بيداب_كلينت_افتح_دودس_ورل` | `pydap.client.open_dods_url` | دالة |
| `بيداب_كلينت_افتح_ملف` | `pydap.client.open_file` | دالة |
| `بيداب_كلينت_افتح_ورل` | `pydap.client.open_url` | دالة |
| `بيداب_كلينت_باتش_سيسيون_فور_شاريد_داب_ذاكرة_مؤقتة` | `pydap.client.patch_session_for_shared_dap_cache` | دالة |
| `بيداب_كلينت_بيانات_تشيك` | `pydap.client.data_check` | دالة |
| `بيداب_كلينت_تدفق` | `pydap.client.stream` | دالة |
| `بيداب_كلينت_تري_جينيرات_كوستوم_مفتاح` | `pydap.client.try_generate_custom_key` | دالة |
| `بيداب_كلينت_جلب_باتش_بيانات` | `pydap.client.get_batch_data` | دالة |
| `بيداب_كلينت_جلب_كمر_ورلس` | `pydap.client.get_cmr_urls` | دالة |
| `بيداب_كلينت_دونلود_كل_ورلس` | `pydap.client.download_all_urls` | دالة |
| `بيداب_كلينت_ريجيستير_كل_فور_باتش` | `pydap.client.register_all_for_batch` | دالة |
| `بيداب_كلينت_ريسولف_باتش_فور_كل_فاريابليس` | `pydap.client.resolve_batch_for_all_variables` | دالة |
| `بيداب_كلينت_ريكوفير_ميسينج_ورل` | `pydap.client.recover_missing_url` | دالة |
| `بيداب_كلينت_سيرفير_فونكتيون` | `pydap.client.ServerFunction` | دالة |
| `بيداب_كلينت_سيرفير_فونكتيون_نتيجة` | `pydap.client.ServerFunctionResult` | دالة |
| `بيداب_كلينت_فونكتيونس` | `pydap.client.Functions` | دالة |
| `بيداب_كلينت_فيتش_باتشيد` | `pydap.client.fetch_batched` | دالة |
| `بيداب_كلينت_فيتش_ديم` | `pydap.client.fetch_dim` | دالة |
| `بيداب_كلينت_فيتش_كونسوليداتيد` | `pydap.client.fetch_consolidated` | دالة |
| `بيداب_كلينت_كومبوت_أساس_ورل_بريفيكس` | `pydap.client.compute_base_url_prefix` | دالة |
| `بيداب_كلينت_كونسوليدات_ميتاداتا` | `pydap.client.consolidate_metadata` | دالة |
| `بيداب_كلينت_ماك_مفتاح_فن` | `pydap.client.make_key_fn` | دالة |
| `بيداب_ليب_ب_64_إلى_بايتات` | `pydap.lib.b64_to_bytes` | دالة |
| `بيداب_ليب_بايتات_ريدير` | `pydap.lib.BytesReader` | دالة |
| `بيداب_ليب_بايتات_ريدير_اطّلع` | `pydap.lib.BytesReader.peek` | دالة |
| `بيداب_ليب_بايتات_ريدير_اقرأ` | `pydap.lib.BytesReader.read` | دالة |
| `بيداب_ليب_بايتات_ريدير_شريحة` | `pydap.lib.BytesReader.slice` | دالة |
| `بيداب_ليب_تدفق_ريدير` | `pydap.lib.StreamReader` | دالة |
| `بيداب_ليب_تدفق_ريدير_اقرأ` | `pydap.lib.StreamReader.read` | دالة |
| `بيداب_ليب_تري` | `pydap.lib.tree` | دالة |
| `بيداب_ليب_جلب_فار` | `pydap.lib.get_var` | دالة |
| `بيداب_ليب_ديكود_كومباكت` | `pydap.lib.decode_compact` | دالة |
| `بيداب_ليب_ديكود_ميسينجداتا` | `pydap.lib.decode_missingdata` | دالة |
| `بيداب_ليب_ديكود_نب_سترينجس` | `pydap.lib.decode_np_strings` | دالة |
| `بيداب_ليب_فيكس_شريحة` | `pydap.lib.fix_slice` | دالة |
| `بيداب_ليب_فيكس_شورثاند` | `pydap.lib.fix_shorthand` | دالة |
| `بيداب_ليب_فيلور` | `pydap.lib.Failure` | دالة |
| `بيداب_ليب_كومبين_سليسيس` | `pydap.lib.combine_slices` | دالة |
| `بيداب_ليب_هيبيرسلاب` | `pydap.lib.hyperslab` | دالة |
| `بيداب_ليب_والك` | `pydap.lib.walk` | دالة |
| `بيداب_ليب_ولد_بايتات_ريدير` | `pydap.lib.old_BytesReader` | دالة |
| `بيداب_ليب_ولد_بايتات_ريدير_اطّلع` | `pydap.lib.old_BytesReader.peek` | دالة |
| `بيداب_ليب_ولد_بايتات_ريدير_اقرأ` | `pydap.lib.old_BytesReader.read` | دالة |
| `بيداب_ليب_ونكوت` | `pydap.lib.unquote` | دالة |
| `بيداب_ليب_ينفلات` | `pydap.lib.inflate` | دالة |
| `بيداب_ليب_ينكود` | `pydap.lib.encode` | دالة |
| `بيداب_موديل_أساس_نوع` | `pydap.model.BaseType` | دالة |
| `بيداب_موديل_أساس_نوع_بويلد_سي` | `pydap.model.BaseType.build_ce` | دالة |
| `بيداب_موديل_أساس_نوع_ريشاب` | `pydap.model.BaseType.reshape` | دالة |
| `بيداب_موديل_أساس_نوع_هل_ديمينسيون_فار` | `pydap.model.BaseType.is_dimension_var` | دالة |
| `بيداب_موديل_أساس_نوع_هل_ريموت_دابداتا` | `pydap.model.BaseType.is_remote_dapdata` | دالة |
| `بيداب_موديل_أساس_نوع_يتيرداتا` | `pydap.model.BaseType.iterdata` | دالة |
| `بيداب_موديل_باتش_بروميس` | `pydap.model.BatchPromise` | دالة |
| `بيداب_موديل_باتش_بروميس_انتظار_فور_نتيجة` | `pydap.model.BatchPromise.wait_for_result` | دالة |
| `بيداب_موديل_باتش_بروميس_ضبط_ريسولتس` | `pydap.model.BatchPromise.set_results` | دالة |
| `بيداب_موديل_باتش_بروميس_هل_ريسولفيد` | `pydap.model.BatchPromise.is_resolved` | دالة |
| `بيداب_موديل_باتش_فوتور_اري` | `pydap.model.BatchFutureArray` | دالة |
| `بيداب_موديل_تسلسل_نوع` | `pydap.model.SequenceType` | دالة |
| `بيداب_موديل_تسلسل_نوع_عناصر` | `pydap.model.SequenceType.items` | دالة |
| `بيداب_موديل_تسلسل_نوع_قيم` | `pydap.model.SequenceType.values` | دالة |
| `بيداب_موديل_تسلسل_نوع_مفاتيح` | `pydap.model.SequenceType.keys` | دالة |
| `بيداب_موديل_تسلسل_نوع_يتيرداتا` | `pydap.model.SequenceType.iterdata` | دالة |
| `بيداب_موديل_جريد_نوع` | `pydap.model.GridType` | دالة |
| `بيداب_موديل_جريد_نوع_ضبط_اوتبوت_جريد` | `pydap.model.GridType.set_output_grid` | دالة |
| `بيداب_موديل_جمّع_نوع` | `pydap.model.GroupType` | دالة |
| `بيداب_موديل_داب_ديكوديد_اري` | `pydap.model.DapDecodedArray` | دالة |
| `بيداب_موديل_داب_نوع` | `pydap.model.DapType` | دالة |
| `بيداب_موديل_داب_نوع_اسيجن_داتاسيت_ريكورسيف` | `pydap.model.DapType.assign_dataset_recursive` | دالة |
| `بيداب_موديل_داب_نوع_تشيلدرين` | `pydap.model.DapType.children` | دالة |
| `بيداب_موديل_داتاسيت_نوع` | `pydap.model.DatasetType` | دالة |
| `بيداب_موديل_داتاسيت_نوع_إلى_نيتكدف` | `pydap.model.DatasetType.to_netcdf` | دالة |
| `بيداب_موديل_داتاسيت_نوع_إنشاء_تسلسل` | `pydap.model.DatasetType.createSequence` | دالة |
| `بيداب_موديل_داتاسيت_نوع_إنشاء_جمّع` | `pydap.model.DatasetType.createGroup` | دالة |
| `بيداب_موديل_داتاسيت_نوع_إنشاء_داب_نوع` | `pydap.model.DatasetType.createDapType` | دالة |
| `بيداب_موديل_داتاسيت_نوع_إنشاء_ستروكتور` | `pydap.model.DatasetType.createStructure` | دالة |
| `بيداب_موديل_داتاسيت_نوع_إنشاء_فاريابل` | `pydap.model.DatasetType.createVariable` | دالة |
| `بيداب_موديل_داتاسيت_نوع_امسح_باتش_حالة` | `pydap.model.DatasetType.clear_batch_state` | دالة |
| `بيداب_موديل_داتاسيت_نوع_امسح_ديم_سليسيس` | `pydap.model.DatasetType.clear_dim_slices` | دالة |
| `بيداب_موديل_داتاسيت_نوع_تشانج_وردير` | `pydap.model.DatasetType.change_order` | دالة |
| `بيداب_موديل_داتاسيت_نوع_ديسابل_باتش_نمط` | `pydap.model.DatasetType.disable_batch_mode` | دالة |
| `بيداب_موديل_داتاسيت_نوع_ريجيستير_ديم_سليسيس` | `pydap.model.DatasetType.register_dim_slices` | دالة |
| `بيداب_موديل_داتاسيت_نوع_ريجيستير_فور_باتش` | `pydap.model.DatasetType.register_for_batch` | دالة |
| `بيداب_موديل_داتاسيت_نوع_كونستروكت_شاريد_ديم_سي` | `pydap.model.DatasetType.construct_shared_dim_ce` | دالة |
| `بيداب_موديل_داتاسيت_نوع_هل_باتش_نمط` | `pydap.model.DatasetType.is_batch_mode` | دالة |
| `بيداب_موديل_داتاسيت_نوع_ينابل_باتش_نمط` | `pydap.model.DatasetType.enable_batch_mode` | دالة |
| `بيداب_موديل_ستروكتور_نوع` | `pydap.model.StructureType` | دالة |
| `بيداب_موديل_ستروكتور_نوع_تري` | `pydap.model.StructureType.tree` | دالة |
| `بيداب_موديل_ستروكتور_نوع_تشيلدرين` | `pydap.model.StructureType.children` | دالة |
| `بيداب_موديل_ستروكتور_نوع_جراوبس` | `pydap.model.StructureType.groups` | دالة |
| `بيداب_موديل_ستروكتور_نوع_جريدس` | `pydap.model.StructureType.grids` | دالة |
| `بيداب_موديل_ستروكتور_نوع_ستروكتوريس` | `pydap.model.StructureType.structures` | دالة |
| `بيداب_موديل_ستروكتور_نوع_سيكوينسيس` | `pydap.model.StructureType.sequences` | دالة |
| `بيداب_موديل_ستروكتور_نوع_فاريابليس` | `pydap.model.StructureType.variables` | دالة |
| `بيداب_موديل_سيلف_كليرينج_اري` | `pydap.model.SelfClearingArray` | دالة |
| `بيداب_نيت_GET` | `pydap.net.GET` | دالة |
| `بيداب_نيت_إنشاء_ريكويست` | `pydap.net.create_request` | دالة |
| `بيداب_نيت_إنشاء_سيسيون` | `pydap.net.create_session` | دالة |
| `بيداب_نيت_بويلد_سيسيون` | `pydap.net.build_session` | دالة |
| `بيداب_نيت_جديد_سيسيون_ويث_سام_ستور` | `pydap.net.new_session_with_same_store` | دالة |
| `بيداب_نيت_جلب_ثريد_سيسيون` | `pydap.net.get_thread_session` | دالة |
| `بيداب_نيت_جلب_ريسبونس` | `pydap.net.get_response` | دالة |
| `بيداب_نيت_جلب_ريكويست` | `pydap.net.get_request` | دالة |
| `بيداب_نيت_جلب_سيسيون` | `pydap.net.get_session` | دالة |
| `بيداب_نيت_ديتيكت_باكيند` | `pydap.net.detect_backend` | دالة |
| `بيداب_نيت_ذاكرة_مؤقتة_ستور_يد` | `pydap.net.cache_store_id` | دالة |
| `بيداب_نيت_ريستور_سيسيون` | `pydap.net.restore_session` | دالة |
| `بيداب_نيت_شاولد_سكيب_ذاكرة_مؤقتة` | `pydap.net.should_skip_cache` | دالة |
| `بيداب_نيت_يكستراكت_سيسيون_حالة` | `pydap.net.extract_session_state` | دالة |
| `بيداب_نيت_ينهيريت_بيرير_هيدير` | `pydap.net.inherit_bearer_header` | دالة |
| `بيداب_وسجي_سف_حمّل_فونكتيونس` | `pydap.wsgi.ssf.load_functions` | دالة |
| `بيداب_وسجي_سف_سيرفير_سيد_فونكتيونس` | `pydap.wsgi.ssf.ServerSideFunctions` | دالة |
| `بيداب_وسجي_سف_يفال_فونكتيون` | `pydap.wsgi.ssf.eval_function` | دالة |
| `بيداب_وسجي_فونكتيونس_بارس_ستيب` | `pydap.wsgi.functions.parse_step` | دالة |
| `بيداب_وسجي_فونكتيونس_باوندس` | `pydap.wsgi.functions.bounds` | دالة |
| `بيداب_وسجي_فونكتيونس_دينسيتي` | `pydap.wsgi.functions.density` | دالة |
| `بيداب_وسجي_فونكتيونس_متوسط` | `pydap.wsgi.functions.mean` | دالة |
| `بيداب_يكسيبتيونس_افتح_ملف_خطأ` | `pydap.exceptions.OpenFileError` | دالة |
| `بيداب_يكسيبتيونس_داب_خطأ` | `pydap.exceptions.DapError` | دالة |
| `بيداب_يكسيبتيونس_سيرفير_خطأ` | `pydap.exceptions.ServerError` | دالة |
| `بيداب_يكسيبتيونس_كلينت_خطأ` | `pydap.exceptions.ClientError` | دالة |
| `بيداب_يكسيبتيونس_كونسترينت_يكسبريسيون_خطأ` | `pydap.exceptions.ConstraintExpressionError` | دالة |
| `بيداب_يكسيبتيونس_هاندلير_خطأ` | `pydap.exceptions.HandlerError` | دالة |
| `بيداب_يكسيبتيونس_يكستينسيون_نوت_سوبورتيد_خطأ` | `pydap.exceptions.ExtensionNotSupportedError` | دالة |
| `بيداب_ريسبونسيس_داس_يندينت` | `pydap.responses.das.INDENT` | ثابت |
| `بيداب_ريسبونسيس_دس_يندينت` | `pydap.responses.dds.INDENT` | ثابت |
| `بيداب_ريسبونسيس_دمر_يندينت` | `pydap.responses.dmr.INDENT` | ثابت |
| `بيداب_ريسبونسيس_دودس_DAP2_ARRAY_طول_NUMPY_TYPE` | `pydap.responses.dods.DAP2_ARRAY_LENGTH_NUMPY_TYPE` | ثابت |
| `بيداب_ريسبونسيس_دودس_END_OF_تسلسل` | `pydap.responses.dods.END_OF_SEQUENCE` | ثابت |
| `بيداب_ريسبونسيس_دودس_START_OF_تسلسل` | `pydap.responses.dods.START_OF_SEQUENCE` | ثابت |
| `بيداب_كلينت_افتراضي_مهلة` | `pydap.client.DEFAULT_TIMEOUT` | ثابت |
| `بيداب_ليب_DAP2_ARRAY_طول_NUMPY_TYPE` | `pydap.lib.DAP2_ARRAY_LENGTH_NUMPY_TYPE` | ثابت |
| `بيداب_ليب_END_OF_تسلسل` | `pydap.lib.END_OF_SEQUENCE` | ثابت |
| `بيداب_ليب_START_OF_تسلسل` | `pydap.lib.START_OF_SEQUENCE` | ثابت |
| `بيداب_ليب_أقصى_حجم` | `pydap.lib.MAXSIZE` | ثابت |
| `بيداب_ليب_افتراضي_مهلة` | `pydap.lib.DEFAULT_TIMEOUT` | ثابت |
| `بيداب_ليب_نص` | `pydap.lib.STRING` | ثابت |
| `بيداب_نيت_افتراضي_مهلة` | `pydap.net.DEFAULT_TIMEOUT` | ثابت |

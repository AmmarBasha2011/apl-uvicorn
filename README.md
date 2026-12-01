# مكتبة uvicorn للغة APL

خادم ASGI. كلمات عربية للغة APL تلف حزمة Python الحقيقية `uvicorn`.

## التثبيت

```
عمار مكتبة تحميل uvicorn
```

أو من داخل مشروعك:

```apl
استورد uvicorn
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `uvicorn`، فلازم تكون متسطبة:

```
pip install uvicorn
```

## الكلمات اللي بتضيفها

**215 عنصراً عربياً** (الدوال: 199، الثوابت: 16).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `يوفيكورن_إعداد_إعداد` | `uvicorn.config.Config` | دالة |
| `يوفيكورن_إعداد_إعداد_بيند_سوكيت` | `uvicorn.config.Config.bind_socket` | دالة |
| `يوفيكورن_إعداد_إعداد_جلب_لوب_فاكتوري` | `uvicorn.config.Config.get_loop_factory` | دالة |
| `يوفيكورن_إعداد_إعداد_حمّل` | `uvicorn.config.Config.load` | دالة |
| `يوفيكورن_إعداد_إعداد_سيتوب_يفينت_لوب` | `uvicorn.config.Config.setup_event_loop` | دالة |
| `يوفيكورن_إعداد_إعداد_كونفيجور_تسجيل` | `uvicorn.config.Config.configure_logging` | دالة |
| `يوفيكورن_إعداد_إنشاء_سل_كونتيكست` | `uvicorn.config.create_ssl_context` | دالة |
| `يوفيكورن_إعداد_ريسولف_ريلود_باتيرنس` | `uvicorn.config.resolve_reload_patterns` | دالة |
| `يوفيكورن_إعداد_هل_دير` | `uvicorn.config.is_dir` | دالة |
| `يوفيكورن_بروتوكولس_هتب_فلو_كونترول_سيرفيك_ونافيلابل` | `uvicorn.protocols.http.flow_control.service_unavailable` | دالة |
| `يوفيكورن_بروتوكولس_هتب_فلو_كونترول_فلو_كونترول` | `uvicorn.protocols.http.flow_control.FlowControl` | دالة |
| `يوفيكورن_بروتوكولس_هتب_فلو_كونترول_فلو_كونترول_باوس_ريدينج` | `uvicorn.protocols.http.flow_control.FlowControl.pause_reading` | دالة |
| `يوفيكورن_بروتوكولس_هتب_فلو_كونترول_فلو_كونترول_باوس_وريتينج` | `uvicorn.protocols.http.flow_control.FlowControl.pause_writing` | دالة |
| `يوفيكورن_بروتوكولس_هتب_فلو_كونترول_فلو_كونترول_درين` | `uvicorn.protocols.http.flow_control.FlowControl.drain` | دالة |
| `يوفيكورن_بروتوكولس_هتب_فلو_كونترول_فلو_كونترول_ريسوم_ريدينج` | `uvicorn.protocols.http.flow_control.FlowControl.resume_reading` | دالة |
| `يوفيكورن_بروتوكولس_هتب_فلو_كونترول_فلو_كونترول_ريسوم_وريتينج` | `uvicorn.protocols.http.flow_control.FlowControl.resume_writing` | دالة |
| `يوفيكورن_بروتوكولس_هتب_ه_11_يمبل_H_11_بروتوكول` | `uvicorn.protocols.http.h11_impl.H11Protocol` | دالة |
| `يوفيكورن_بروتوكولس_هتب_ه_11_يمبل_H_11_بروتوكول_باوس_وريتينج` | `uvicorn.protocols.http.h11_impl.H11Protocol.pause_writing` | دالة |
| `يوفيكورن_بروتوكولس_هتب_ه_11_يمبل_H_11_بروتوكول_بيانات_ريسيفيد` | `uvicorn.protocols.http.h11_impl.H11Protocol.data_received` | دالة |
| `يوفيكورن_بروتوكولس_هتب_ه_11_يمبل_H_11_بروتوكول_ريسوم_وريتينج` | `uvicorn.protocols.http.h11_impl.H11Protocol.resume_writing` | دالة |
| `يوفيكورن_بروتوكولس_هتب_ه_11_يمبل_H_11_بروتوكول_سيند_400_ريسبونس` | `uvicorn.protocols.http.h11_impl.H11Protocol.send_400_response` | دالة |
| `يوفيكورن_بروتوكولس_هتب_ه_11_يمبل_H_11_بروتوكول_شوتدون` | `uvicorn.protocols.http.h11_impl.H11Protocol.shutdown` | دالة |
| `يوفيكورن_بروتوكولس_هتب_ه_11_يمبل_H_11_بروتوكول_عند_ريسبونس_كومبليت` | `uvicorn.protocols.http.h11_impl.H11Protocol.on_response_complete` | دالة |
| `يوفيكورن_بروتوكولس_هتب_ه_11_يمبل_H_11_بروتوكول_كونيكتيون_لوست` | `uvicorn.protocols.http.h11_impl.H11Protocol.connection_lost` | دالة |
| `يوفيكورن_بروتوكولس_هتب_ه_11_يمبل_H_11_بروتوكول_كونيكتيون_ماد` | `uvicorn.protocols.http.h11_impl.H11Protocol.connection_made` | دالة |
| `يوفيكورن_بروتوكولس_هتب_ه_11_يمبل_H_11_بروتوكول_مهلة_كيب_اليف_هاندلير` | `uvicorn.protocols.http.h11_impl.H11Protocol.timeout_keep_alive_handler` | دالة |
| `يوفيكورن_بروتوكولس_هتب_ه_11_يمبل_H_11_بروتوكول_هاندل_ويبسوكيت_وبجراد` | `uvicorn.protocols.http.h11_impl.H11Protocol.handle_websocket_upgrade` | دالة |
| `يوفيكورن_بروتوكولس_هتب_ه_11_يمبل_H_11_بروتوكول_هاندل_يفينتس` | `uvicorn.protocols.http.h11_impl.H11Protocol.handle_events` | دالة |
| `يوفيكورن_بروتوكولس_هتب_ه_11_يمبل_H_11_بروتوكول_يوف_ريسيفيد` | `uvicorn.protocols.http.h11_impl.H11Protocol.eof_received` | دالة |
| `يوفيكورن_بروتوكولس_هتب_ه_11_يمبل_ريكويست_ريسبونس_دورة` | `uvicorn.protocols.http.h11_impl.RequestResponseCycle` | دالة |
| `يوفيكورن_بروتوكولس_هتب_ه_11_يمبل_ريكويست_ريسبونس_دورة_ريسيف` | `uvicorn.protocols.http.h11_impl.RequestResponseCycle.receive` | دالة |
| `يوفيكورن_بروتوكولس_هتب_ه_11_يمبل_ريكويست_ريسبونس_دورة_سيند` | `uvicorn.protocols.http.h11_impl.RequestResponseCycle.send` | دالة |
| `يوفيكورن_بروتوكولس_هتب_ه_11_يمبل_ريكويست_ريسبونس_دورة_سيند_500_ريسبونس` | `uvicorn.protocols.http.h11_impl.RequestResponseCycle.send_500_response` | دالة |
| `يوفيكورن_بروتوكولس_هتب_ه_11_يمبل_ريكويست_ريسبونس_دورة_شغّل_اسجي` | `uvicorn.protocols.http.h11_impl.RequestResponseCycle.run_asgi` | دالة |
| `يوفيكورن_بروتوكولس_هتب_هتبتولس_يمبل_ريكويست_ريسبونس_دورة` | `uvicorn.protocols.http.httptools_impl.RequestResponseCycle` | دالة |
| `يوفيكورن_بروتوكولس_هتب_هتبتولس_يمبل_ريكويست_ريسبونس_دورة_ريسيف` | `uvicorn.protocols.http.httptools_impl.RequestResponseCycle.receive` | دالة |
| `يوفيكورن_بروتوكولس_هتب_هتبتولس_يمبل_ريكويست_ريسبونس_دورة_سيند` | `uvicorn.protocols.http.httptools_impl.RequestResponseCycle.send` | دالة |
| `يوفيكورن_بروتوكولس_هتب_هتبتولس_يمبل_ريكويست_ريسبونس_دورة_سيند_500_ريسبونس` | `uvicorn.protocols.http.httptools_impl.RequestResponseCycle.send_500_response` | دالة |
| `يوفيكورن_بروتوكولس_هتب_هتبتولس_يمبل_ريكويست_ريسبونس_دورة_شغّل_اسجي` | `uvicorn.protocols.http.httptools_impl.RequestResponseCycle.run_asgi` | دالة |
| `يوفيكورن_بروتوكولس_هتب_هتبتولس_يمبل_هتب_تولس_بروتوكول` | `uvicorn.protocols.http.httptools_impl.HttpToolsProtocol` | دالة |
| `يوفيكورن_بروتوكولس_هتب_هتبتولس_يمبل_هتب_تولس_بروتوكول_باوس_وريتينج` | `uvicorn.protocols.http.httptools_impl.HttpToolsProtocol.pause_writing` | دالة |
| `يوفيكورن_بروتوكولس_هتب_هتبتولس_يمبل_هتب_تولس_بروتوكول_بيانات_ريسيفيد` | `uvicorn.protocols.http.httptools_impl.HttpToolsProtocol.data_received` | دالة |
| `يوفيكورن_بروتوكولس_هتب_هتبتولس_يمبل_هتب_تولس_بروتوكول_ريسوم_وريتينج` | `uvicorn.protocols.http.httptools_impl.HttpToolsProtocol.resume_writing` | دالة |
| `يوفيكورن_بروتوكولس_هتب_هتبتولس_يمبل_هتب_تولس_بروتوكول_سيند_400_ريسبونس` | `uvicorn.protocols.http.httptools_impl.HttpToolsProtocol.send_400_response` | دالة |
| `يوفيكورن_بروتوكولس_هتب_هتبتولس_يمبل_هتب_تولس_بروتوكول_شوتدون` | `uvicorn.protocols.http.httptools_impl.HttpToolsProtocol.shutdown` | دالة |
| `يوفيكورن_بروتوكولس_هتب_هتبتولس_يمبل_هتب_تولس_بروتوكول_عند_بودي` | `uvicorn.protocols.http.httptools_impl.HttpToolsProtocol.on_body` | دالة |
| `يوفيكورن_بروتوكولس_هتب_هتبتولس_يمبل_هتب_تولس_بروتوكول_عند_ريسبونس_كومبليت` | `uvicorn.protocols.http.httptools_impl.HttpToolsProtocol.on_response_complete` | دالة |
| `يوفيكورن_بروتوكولس_هتب_هتبتولس_يمبل_هتب_تولس_بروتوكول_عند_ميساج_بداية` | `uvicorn.protocols.http.httptools_impl.HttpToolsProtocol.on_message_begin` | دالة |
| `يوفيكورن_بروتوكولس_هتب_هتبتولس_يمبل_هتب_تولس_بروتوكول_عند_ميساج_كومبليت` | `uvicorn.protocols.http.httptools_impl.HttpToolsProtocol.on_message_complete` | دالة |
| `يوفيكورن_بروتوكولس_هتب_هتبتولس_يمبل_هتب_تولس_بروتوكول_عند_هيدير` | `uvicorn.protocols.http.httptools_impl.HttpToolsProtocol.on_header` | دالة |
| `يوفيكورن_بروتوكولس_هتب_هتبتولس_يمبل_هتب_تولس_بروتوكول_عند_هيديرس_كومبليت` | `uvicorn.protocols.http.httptools_impl.HttpToolsProtocol.on_headers_complete` | دالة |
| `يوفيكورن_بروتوكولس_هتب_هتبتولس_يمبل_هتب_تولس_بروتوكول_عند_ورل` | `uvicorn.protocols.http.httptools_impl.HttpToolsProtocol.on_url` | دالة |
| `يوفيكورن_بروتوكولس_هتب_هتبتولس_يمبل_هتب_تولس_بروتوكول_كونيكتيون_لوست` | `uvicorn.protocols.http.httptools_impl.HttpToolsProtocol.connection_lost` | دالة |
| `يوفيكورن_بروتوكولس_هتب_هتبتولس_يمبل_هتب_تولس_بروتوكول_كونيكتيون_ماد` | `uvicorn.protocols.http.httptools_impl.HttpToolsProtocol.connection_made` | دالة |
| `يوفيكورن_بروتوكولس_هتب_هتبتولس_يمبل_هتب_تولس_بروتوكول_مهلة_كيب_اليف_هاندلير` | `uvicorn.protocols.http.httptools_impl.HttpToolsProtocol.timeout_keep_alive_handler` | دالة |
| `يوفيكورن_بروتوكولس_هتب_هتبتولس_يمبل_هتب_تولس_بروتوكول_هاندل_ويبسوكيت_وبجراد` | `uvicorn.protocols.http.httptools_impl.HttpToolsProtocol.handle_websocket_upgrade` | دالة |
| `يوفيكورن_بروتوكولس_هتب_هتبتولس_يمبل_هتب_تولس_بروتوكول_يوف_ريسيفيد` | `uvicorn.protocols.http.httptools_impl.HttpToolsProtocol.eof_received` | دالة |
| `يوفيكورن_بروتوكولس_وتيلس_جلب_ريموت_ادر` | `uvicorn.protocols.utils.get_remote_addr` | دالة |
| `يوفيكورن_بروتوكولس_وتيلس_جلب_كلينت_ادر` | `uvicorn.protocols.utils.get_client_addr` | دالة |
| `يوفيكورن_بروتوكولس_وتيلس_جلب_لوكال_ادر` | `uvicorn.protocols.utils.get_local_addr` | دالة |
| `يوفيكورن_بروتوكولس_وتيلس_جلب_مسار_ويث_كويري_نص` | `uvicorn.protocols.utils.get_path_with_query_string` | دالة |
| `يوفيكورن_بروتوكولس_وتيلس_كلينت_ديسكونيكتيد` | `uvicorn.protocols.utils.ClientDisconnected` | دالة |
| `يوفيكورن_بروتوكولس_وتيلس_هل_سل` | `uvicorn.protocols.utils.is_ssl` | دالة |
| `يوفيكورن_بروتوكولس_ويبسوكيتس_وسبروتو_يمبل_WS_بروتوكول` | `uvicorn.protocols.websockets.wsproto_impl.WSProtocol` | دالة |
| `يوفيكورن_بروتوكولس_ويبسوكيتس_وسبروتو_يمبل_WS_بروتوكول_باوس_وريتينج` | `uvicorn.protocols.websockets.wsproto_impl.WSProtocol.pause_writing` | دالة |
| `يوفيكورن_بروتوكولس_ويبسوكيتس_وسبروتو_يمبل_WS_بروتوكول_بيانات_ريسيفيد` | `uvicorn.protocols.websockets.wsproto_impl.WSProtocol.data_received` | دالة |
| `يوفيكورن_بروتوكولس_ويبسوكيتس_وسبروتو_يمبل_WS_بروتوكول_ريسوم_وريتينج` | `uvicorn.protocols.websockets.wsproto_impl.WSProtocol.resume_writing` | دالة |
| `يوفيكورن_بروتوكولس_ويبسوكيتس_وسبروتو_يمبل_WS_بروتوكول_ريسيف` | `uvicorn.protocols.websockets.wsproto_impl.WSProtocol.receive` | دالة |
| `يوفيكورن_بروتوكولس_ويبسوكيتس_وسبروتو_يمبل_WS_بروتوكول_سيند` | `uvicorn.protocols.websockets.wsproto_impl.WSProtocol.send` | دالة |
| `يوفيكورن_بروتوكولس_ويبسوكيتس_وسبروتو_يمبل_WS_بروتوكول_سيند_500_ريسبونس` | `uvicorn.protocols.websockets.wsproto_impl.WSProtocol.send_500_response` | دالة |
| `يوفيكورن_بروتوكولس_ويبسوكيتس_وسبروتو_يمبل_WS_بروتوكول_شغّل_اسجي` | `uvicorn.protocols.websockets.wsproto_impl.WSProtocol.run_asgi` | دالة |
| `يوفيكورن_بروتوكولس_ويبسوكيتس_وسبروتو_يمبل_WS_بروتوكول_شوتدون` | `uvicorn.protocols.websockets.wsproto_impl.WSProtocol.shutdown` | دالة |
| `يوفيكورن_بروتوكولس_ويبسوكيتس_وسبروتو_يمبل_WS_بروتوكول_عند_تاسك_كومبليت` | `uvicorn.protocols.websockets.wsproto_impl.WSProtocol.on_task_complete` | دالة |
| `يوفيكورن_بروتوكولس_ويبسوكيتس_وسبروتو_يمبل_WS_بروتوكول_كونيكتيون_لوست` | `uvicorn.protocols.websockets.wsproto_impl.WSProtocol.connection_lost` | دالة |
| `يوفيكورن_بروتوكولس_ويبسوكيتس_وسبروتو_يمبل_WS_بروتوكول_كونيكتيون_ماد` | `uvicorn.protocols.websockets.wsproto_impl.WSProtocol.connection_made` | دالة |
| `يوفيكورن_بروتوكولس_ويبسوكيتس_وسبروتو_يمبل_WS_بروتوكول_هاندل_أغلق` | `uvicorn.protocols.websockets.wsproto_impl.WSProtocol.handle_close` | دالة |
| `يوفيكورن_بروتوكولس_ويبسوكيتس_وسبروتو_يمبل_WS_بروتوكول_هاندل_بايتات` | `uvicorn.protocols.websockets.wsproto_impl.WSProtocol.handle_bytes` | دالة |
| `يوفيكورن_بروتوكولس_ويبسوكيتس_وسبروتو_يمبل_WS_بروتوكول_هاندل_بينج` | `uvicorn.protocols.websockets.wsproto_impl.WSProtocol.handle_ping` | دالة |
| `يوفيكورن_بروتوكولس_ويبسوكيتس_وسبروتو_يمبل_WS_بروتوكول_هاندل_كونيكت` | `uvicorn.protocols.websockets.wsproto_impl.WSProtocol.handle_connect` | دالة |
| `يوفيكورن_بروتوكولس_ويبسوكيتس_وسبروتو_يمبل_WS_بروتوكول_هاندل_نص` | `uvicorn.protocols.websockets.wsproto_impl.WSProtocol.handle_text` | دالة |
| `يوفيكورن_بروتوكولس_ويبسوكيتس_وسبروتو_يمبل_WS_بروتوكول_هاندل_يفينتس` | `uvicorn.protocols.websockets.wsproto_impl.WSProtocol.handle_events` | دالة |
| `يوفيكورن_بروتوكولس_ويبسوكيتس_وسبروتو_يمبل_WS_بروتوكول_يوف_ريسيفيد` | `uvicorn.protocols.websockets.wsproto_impl.WSProtocol.eof_received` | دالة |
| `يوفيكورن_بروتوكولس_ويبسوكيتس_ويبسوكيتس_سانسيو_يمبل_ويب_سوكيتس_سانس_IO_بروتوكول` | `uvicorn.protocols.websockets.websockets_sansio_impl.WebSocketsSansIOProtocol` | دالة |
| `يوفيكورن_بروتوكولس_ويبسوكيتس_ويبسوكيتس_سانسيو_يمبل_ويب_سوكيتس_سانس_IO_بروتوكول_بيانات_ريسيفيد` | `uvicorn.protocols.websockets.websockets_sansio_impl.WebSocketsSansIOProtocol.data_received` | دالة |
| `يوفيكورن_بروتوكولس_ويبسوكيتس_ويبسوكيتس_سانسيو_يمبل_ويب_سوكيتس_سانس_IO_بروتوكول_ريسيف` | `uvicorn.protocols.websockets.websockets_sansio_impl.WebSocketsSansIOProtocol.receive` | دالة |
| `يوفيكورن_بروتوكولس_ويبسوكيتس_ويبسوكيتس_سانسيو_يمبل_ويب_سوكيتس_سانس_IO_بروتوكول_سيند` | `uvicorn.protocols.websockets.websockets_sansio_impl.WebSocketsSansIOProtocol.send` | دالة |
| `يوفيكورن_بروتوكولس_ويبسوكيتس_ويبسوكيتس_سانسيو_يمبل_ويب_سوكيتس_سانس_IO_بروتوكول_سيند_500_ريسبونس` | `uvicorn.protocols.websockets.websockets_sansio_impl.WebSocketsSansIOProtocol.send_500_response` | دالة |
| `يوفيكورن_بروتوكولس_ويبسوكيتس_ويبسوكيتس_سانسيو_يمبل_ويب_سوكيتس_سانس_IO_بروتوكول_سيند_ريسيف_يفينت_إلى_اب` | `uvicorn.protocols.websockets.websockets_sansio_impl.WebSocketsSansIOProtocol.send_receive_event_to_app` | دالة |
| `يوفيكورن_بروتوكولس_ويبسوكيتس_ويبسوكيتس_سانسيو_يمبل_ويب_سوكيتس_سانس_IO_بروتوكول_شغّل_اسجي` | `uvicorn.protocols.websockets.websockets_sansio_impl.WebSocketsSansIOProtocol.run_asgi` | دالة |
| `يوفيكورن_بروتوكولس_ويبسوكيتس_ويبسوكيتس_سانسيو_يمبل_ويب_سوكيتس_سانس_IO_بروتوكول_شوتدون` | `uvicorn.protocols.websockets.websockets_sansio_impl.WebSocketsSansIOProtocol.shutdown` | دالة |
| `يوفيكورن_بروتوكولس_ويبسوكيتس_ويبسوكيتس_سانسيو_يمبل_ويب_سوكيتس_سانس_IO_بروتوكول_عند_تاسك_كومبليت` | `uvicorn.protocols.websockets.websockets_sansio_impl.WebSocketsSansIOProtocol.on_task_complete` | دالة |
| `يوفيكورن_بروتوكولس_ويبسوكيتس_ويبسوكيتس_سانسيو_يمبل_ويب_سوكيتس_سانس_IO_بروتوكول_كونيكتيون_لوست` | `uvicorn.protocols.websockets.websockets_sansio_impl.WebSocketsSansIOProtocol.connection_lost` | دالة |
| `يوفيكورن_بروتوكولس_ويبسوكيتس_ويبسوكيتس_سانسيو_يمبل_ويب_سوكيتس_سانس_IO_بروتوكول_كونيكتيون_ماد` | `uvicorn.protocols.websockets.websockets_sansio_impl.WebSocketsSansIOProtocol.connection_made` | دالة |
| `يوفيكورن_بروتوكولس_ويبسوكيتس_ويبسوكيتس_سانسيو_يمبل_ويب_سوكيتس_سانس_IO_بروتوكول_هاندل_أغلق` | `uvicorn.protocols.websockets.websockets_sansio_impl.WebSocketsSansIOProtocol.handle_close` | دالة |
| `يوفيكورن_بروتوكولس_ويبسوكيتس_ويبسوكيتس_سانسيو_يمبل_ويب_سوكيتس_سانس_IO_بروتوكول_هاندل_بارسير_استثناء` | `uvicorn.protocols.websockets.websockets_sansio_impl.WebSocketsSansIOProtocol.handle_parser_exception` | دالة |
| `يوفيكورن_بروتوكولس_ويبسوكيتس_ويبسوكيتس_سانسيو_يمبل_ويب_سوكيتس_سانس_IO_بروتوكول_هاندل_بايتات` | `uvicorn.protocols.websockets.websockets_sansio_impl.WebSocketsSansIOProtocol.handle_bytes` | دالة |
| `يوفيكورن_بروتوكولس_ويبسوكيتس_ويبسوكيتس_سانسيو_يمبل_ويب_سوكيتس_سانس_IO_بروتوكول_هاندل_بينج` | `uvicorn.protocols.websockets.websockets_sansio_impl.WebSocketsSansIOProtocol.handle_ping` | دالة |
| `يوفيكورن_بروتوكولس_ويبسوكيتس_ويبسوكيتس_سانسيو_يمبل_ويب_سوكيتس_سانس_IO_بروتوكول_هاندل_كونت` | `uvicorn.protocols.websockets.websockets_sansio_impl.WebSocketsSansIOProtocol.handle_cont` | دالة |
| `يوفيكورن_بروتوكولس_ويبسوكيتس_ويبسوكيتس_سانسيو_يمبل_ويب_سوكيتس_سانس_IO_بروتوكول_هاندل_كونيكت` | `uvicorn.protocols.websockets.websockets_sansio_impl.WebSocketsSansIOProtocol.handle_connect` | دالة |
| `يوفيكورن_بروتوكولس_ويبسوكيتس_ويبسوكيتس_سانسيو_يمبل_ويب_سوكيتس_سانس_IO_بروتوكول_هاندل_نص` | `uvicorn.protocols.websockets.websockets_sansio_impl.WebSocketsSansIOProtocol.handle_text` | دالة |
| `يوفيكورن_بروتوكولس_ويبسوكيتس_ويبسوكيتس_سانسيو_يمبل_ويب_سوكيتس_سانس_IO_بروتوكول_هاندل_يفينتس` | `uvicorn.protocols.websockets.websockets_sansio_impl.WebSocketsSansIOProtocol.handle_events` | دالة |
| `يوفيكورن_بروتوكولس_ويبسوكيتس_ويبسوكيتس_سانسيو_يمبل_ويب_سوكيتس_سانس_IO_بروتوكول_يوف_ريسيفيد` | `uvicorn.protocols.websockets.websockets_sansio_impl.WebSocketsSansIOProtocol.eof_received` | دالة |
| `يوفيكورن_بروتوكولس_ويبسوكيتس_ويبسوكيتس_يمبل_سيرفير` | `uvicorn.protocols.websockets.websockets_impl.Server` | دالة |
| `يوفيكورن_بروتوكولس_ويبسوكيتس_ويبسوكيتس_يمبل_سيرفير_ريجيستير` | `uvicorn.protocols.websockets.websockets_impl.Server.register` | دالة |
| `يوفيكورن_بروتوكولس_ويبسوكيتس_ويبسوكيتس_يمبل_سيرفير_هل_سيرفينج` | `uvicorn.protocols.websockets.websockets_impl.Server.is_serving` | دالة |
| `يوفيكورن_بروتوكولس_ويبسوكيتس_ويبسوكيتس_يمبل_سيرفير_ونريجيستير` | `uvicorn.protocols.websockets.websockets_impl.Server.unregister` | دالة |
| `يوفيكورن_بروتوكولس_ويبسوكيتس_ويبسوكيتس_يمبل_ويب_سوكيت_بروتوكول` | `uvicorn.protocols.websockets.websockets_impl.WebSocketProtocol` | دالة |
| `يوفيكورن_بروتوكولس_ويبسوكيتس_ويبسوكيتس_يمبل_ويب_سوكيت_بروتوكول_اسجي_ريسيف` | `uvicorn.protocols.websockets.websockets_impl.WebSocketProtocol.asgi_receive` | دالة |
| `يوفيكورن_بروتوكولس_ويبسوكيتس_ويبسوكيتس_يمبل_ويب_سوكيت_بروتوكول_اسجي_سيند` | `uvicorn.protocols.websockets.websockets_impl.WebSocketProtocol.asgi_send` | دالة |
| `يوفيكورن_بروتوكولس_ويبسوكيتس_ويبسوكيتس_يمبل_ويب_سوكيت_بروتوكول_بروسيس_ريكويست` | `uvicorn.protocols.websockets.websockets_impl.WebSocketProtocol.process_request` | دالة |
| `يوفيكورن_بروتوكولس_ويبسوكيتس_ويبسوكيتس_يمبل_ويب_سوكيت_بروتوكول_بروسيس_سوبروتوكول` | `uvicorn.protocols.websockets.websockets_impl.WebSocketProtocol.process_subprotocol` | دالة |
| `يوفيكورن_بروتوكولس_ويبسوكيتس_ويبسوكيتس_يمبل_ويب_سوكيت_بروتوكول_سيند_500_ريسبونس` | `uvicorn.protocols.websockets.websockets_impl.WebSocketProtocol.send_500_response` | دالة |
| `يوفيكورن_بروتوكولس_ويبسوكيتس_ويبسوكيتس_يمبل_ويب_سوكيت_بروتوكول_شغّل_اسجي` | `uvicorn.protocols.websockets.websockets_impl.WebSocketProtocol.run_asgi` | دالة |
| `يوفيكورن_بروتوكولس_ويبسوكيتس_ويبسوكيتس_يمبل_ويب_سوكيت_بروتوكول_شوتدون` | `uvicorn.protocols.websockets.websockets_impl.WebSocketProtocol.shutdown` | دالة |
| `يوفيكورن_بروتوكولس_ويبسوكيتس_ويبسوكيتس_يمبل_ويب_سوكيت_بروتوكول_عند_تاسك_كومبليت` | `uvicorn.protocols.websockets.websockets_impl.WebSocketProtocol.on_task_complete` | دالة |
| `يوفيكورن_بروتوكولس_ويبسوكيتس_ويبسوكيتس_يمبل_ويب_سوكيت_بروتوكول_كونيكتيون_لوست` | `uvicorn.protocols.websockets.websockets_impl.WebSocketProtocol.connection_lost` | دالة |
| `يوفيكورن_بروتوكولس_ويبسوكيتس_ويبسوكيتس_يمبل_ويب_سوكيت_بروتوكول_كونيكتيون_ماد` | `uvicorn.protocols.websockets.websockets_impl.WebSocketProtocol.connection_made` | دالة |
| `يوفيكورن_بروتوكولس_ويبسوكيتس_ويبسوكيتس_يمبل_ويب_سوكيت_بروتوكول_وس_هاندلير` | `uvicorn.protocols.websockets.websockets_impl.WebSocketProtocol.ws_handler` | دالة |
| `يوفيكورن_تسجيل_افتراضي_فورماتير` | `uvicorn.logging.DefaultFormatter` | دالة |
| `يوفيكورن_تسجيل_افتراضي_فورماتير_شاولد_وس_كولورس` | `uvicorn.logging.DefaultFormatter.should_use_colors` | دالة |
| `يوفيكورن_تسجيل_اكسيس_فورماتير` | `uvicorn.logging.AccessFormatter` | دالة |
| `يوفيكورن_تسجيل_اكسيس_فورماتير_جلب_ستاتوس_كود` | `uvicorn.logging.AccessFormatter.get_status_code` | دالة |
| `يوفيكورن_تسجيل_اكسيس_فورماتير_فورمات_ميساج` | `uvicorn.logging.AccessFormatter.formatMessage` | دالة |
| `يوفيكورن_تسجيل_كولاوريزيد_فورماتير` | `uvicorn.logging.ColourizedFormatter` | دالة |
| `يوفيكورن_تسجيل_كولاوريزيد_فورماتير_شاولد_وس_كولورس` | `uvicorn.logging.ColourizedFormatter.should_use_colors` | دالة |
| `يوفيكورن_تسجيل_كولاوريزيد_فورماتير_فورمات_ميساج` | `uvicorn.logging.ColourizedFormatter.formatMessage` | دالة |
| `يوفيكورن_تسجيل_كولاوريزيد_فورماتير_كولور_ليفيل_اسم` | `uvicorn.logging.ColourizedFormatter.color_level_name` | دالة |
| `يوفيكورن_سوبيرفيسورس_باسيريلود_أساس_ريلود` | `uvicorn.supervisors.basereload.BaseReload` | دالة |
| `يوفيكورن_سوبيرفيسورس_باسيريلود_أساس_ريلود_باوس` | `uvicorn.supervisors.basereload.BaseReload.pause` | دالة |
| `يوفيكورن_سوبيرفيسورس_باسيريلود_أساس_ريلود_ريستارت` | `uvicorn.supervisors.basereload.BaseReload.restart` | دالة |
| `يوفيكورن_سوبيرفيسورس_باسيريلود_أساس_ريلود_ستارتوب` | `uvicorn.supervisors.basereload.BaseReload.startup` | دالة |
| `يوفيكورن_سوبيرفيسورس_باسيريلود_أساس_ريلود_سيجنال_هاندلير` | `uvicorn.supervisors.basereload.BaseReload.signal_handler` | دالة |
| `يوفيكورن_سوبيرفيسورس_باسيريلود_أساس_ريلود_شاولد_ريستارت` | `uvicorn.supervisors.basereload.BaseReload.should_restart` | دالة |
| `يوفيكورن_سوبيرفيسورس_باسيريلود_أساس_ريلود_شغّل` | `uvicorn.supervisors.basereload.BaseReload.run` | دالة |
| `يوفيكورن_سوبيرفيسورس_باسيريلود_أساس_ريلود_شوتدون` | `uvicorn.supervisors.basereload.BaseReload.shutdown` | دالة |
| `يوفيكورن_سوبيرفيسورس_ستاتريلود_حالة_ريلود` | `uvicorn.supervisors.statreload.StatReload` | دالة |
| `يوفيكورن_سوبيرفيسورس_ستاتريلود_حالة_ريلود_تكرار_بي_فيليس` | `uvicorn.supervisors.statreload.StatReload.iter_py_files` | دالة |
| `يوفيكورن_سوبيرفيسورس_ستاتريلود_حالة_ريلود_ريستارت` | `uvicorn.supervisors.statreload.StatReload.restart` | دالة |
| `يوفيكورن_سوبيرفيسورس_ستاتريلود_حالة_ريلود_شاولد_ريستارت` | `uvicorn.supervisors.statreload.StatReload.should_restart` | دالة |
| `يوفيكورن_سوبيرفيسورس_مولتيبروسيس_بروسيس` | `uvicorn.supervisors.multiprocess.Process` | دالة |
| `يوفيكورن_سوبيرفيسورس_مولتيبروسيس_بروسيس_اربط` | `uvicorn.supervisors.multiprocess.Process.join` | دالة |
| `يوفيكورن_سوبيرفيسورس_مولتيبروسيس_بروسيس_بدء` | `uvicorn.supervisors.multiprocess.Process.start` | دالة |
| `يوفيكورن_سوبيرفيسورس_مولتيبروسيس_بروسيس_بونج` | `uvicorn.supervisors.multiprocess.Process.pong` | دالة |
| `يوفيكورن_سوبيرفيسورس_مولتيبروسيس_بروسيس_بينج` | `uvicorn.supervisors.multiprocess.Process.ping` | دالة |
| `يوفيكورن_سوبيرفيسورس_مولتيبروسيس_بروسيس_تارجيت` | `uvicorn.supervisors.multiprocess.Process.target` | دالة |
| `يوفيكورن_سوبيرفيسورس_مولتيبروسيس_بروسيس_تيرمينات` | `uvicorn.supervisors.multiprocess.Process.terminate` | دالة |
| `يوفيكورن_سوبيرفيسورس_مولتيبروسيس_بروسيس_دائماً_بونج` | `uvicorn.supervisors.multiprocess.Process.always_pong` | دالة |
| `يوفيكورن_سوبيرفيسورس_مولتيبروسيس_بروسيس_كيل` | `uvicorn.supervisors.multiprocess.Process.kill` | دالة |
| `يوفيكورن_سوبيرفيسورس_مولتيبروسيس_بروسيس_هل_اليف` | `uvicorn.supervisors.multiprocess.Process.is_alive` | دالة |
| `يوفيكورن_سوبيرفيسورس_مولتيبروسيس_مولتيبروسيس` | `uvicorn.supervisors.multiprocess.Multiprocess` | دالة |
| `يوفيكورن_سوبيرفيسورس_مولتيبروسيس_مولتيبروسيس_اربط_كل` | `uvicorn.supervisors.multiprocess.Multiprocess.join_all` | دالة |
| `يوفيكورن_سوبيرفيسورس_مولتيبروسيس_مولتيبروسيس_تيرمينات_كل` | `uvicorn.supervisors.multiprocess.Multiprocess.terminate_all` | دالة |
| `يوفيكورن_سوبيرفيسورس_مولتيبروسيس_مولتيبروسيس_ريستارت_كل` | `uvicorn.supervisors.multiprocess.Multiprocess.restart_all` | دالة |
| `يوفيكورن_سوبيرفيسورس_مولتيبروسيس_مولتيبروسيس_شغّل` | `uvicorn.supervisors.multiprocess.Multiprocess.run` | دالة |
| `يوفيكورن_سوبيرفيسورس_مولتيبروسيس_مولتيبروسيس_كيب_سوبروسيس_اليف` | `uvicorn.supervisors.multiprocess.Multiprocess.keep_subprocess_alive` | دالة |
| `يوفيكورن_سوبيرفيسورس_مولتيبروسيس_مولتيبروسيس_هاندل_بريك` | `uvicorn.supervisors.multiprocess.Multiprocess.handle_break` | دالة |
| `يوفيكورن_سوبيرفيسورس_مولتيبروسيس_مولتيبروسيس_هاندل_تاو` | `uvicorn.supervisors.multiprocess.Multiprocess.handle_ttou` | دالة |
| `يوفيكورن_سوبيرفيسورس_مولتيبروسيس_مولتيبروسيس_هاندل_تيرم` | `uvicorn.supervisors.multiprocess.Multiprocess.handle_term` | دالة |
| `يوفيكورن_سوبيرفيسورس_مولتيبروسيس_مولتيبروسيس_هاندل_تين` | `uvicorn.supervisors.multiprocess.Multiprocess.handle_ttin` | دالة |
| `يوفيكورن_سوبيرفيسورس_مولتيبروسيس_مولتيبروسيس_هاندل_سيجنالس` | `uvicorn.supervisors.multiprocess.Multiprocess.handle_signals` | دالة |
| `يوفيكورن_سوبيرفيسورس_مولتيبروسيس_مولتيبروسيس_هاندل_صحيح` | `uvicorn.supervisors.multiprocess.Multiprocess.handle_int` | دالة |
| `يوفيكورن_سوبيرفيسورس_مولتيبروسيس_مولتيبروسيس_هاندل_هوب` | `uvicorn.supervisors.multiprocess.Multiprocess.handle_hup` | دالة |
| `يوفيكورن_سوبيرفيسورس_مولتيبروسيس_مولتيبروسيس_ينيت_بروسيسيس` | `uvicorn.supervisors.multiprocess.Multiprocess.init_processes` | دالة |
| `يوفيكورن_سوبيرفيسورس_واتشفيليسريلود_ملف_صفّي` | `uvicorn.supervisors.watchfilesreload.FileFilter` | دالة |
| `يوفيكورن_سوبيرفيسورس_واتشفيليسريلود_واتش_فيليس_ريلود` | `uvicorn.supervisors.watchfilesreload.WatchFilesReload` | دالة |
| `يوفيكورن_سوبيرفيسورس_واتشفيليسريلود_واتش_فيليس_ريلود_شاولد_ريستارت` | `uvicorn.supervisors.watchfilesreload.WatchFilesReload.should_restart` | دالة |
| `يوفيكورن_سيرفير_سيرفير` | `uvicorn.server.Server` | دالة |
| `يوفيكورن_سيرفير_سيرفير_حالة` | `uvicorn.server.ServerState` | دالة |
| `يوفيكورن_سيرفير_سيرفير_حد_أقصى_ريكويستس` | `uvicorn.server.Server.limit_max_requests` | دالة |
| `يوفيكورن_سيرفير_سيرفير_ستارتوب` | `uvicorn.server.Server.startup` | دالة |
| `يوفيكورن_سيرفير_سيرفير_سيرف` | `uvicorn.server.Server.serve` | دالة |
| `يوفيكورن_سيرفير_سيرفير_شغّل` | `uvicorn.server.Server.run` | دالة |
| `يوفيكورن_سيرفير_سيرفير_شوتدون` | `uvicorn.server.Server.shutdown` | دالة |
| `يوفيكورن_سيرفير_سيرفير_عند_تيك` | `uvicorn.server.Server.on_tick` | دالة |
| `يوفيكورن_سيرفير_سيرفير_كابتور_سيجنالس` | `uvicorn.server.Server.capture_signals` | دالة |
| `يوفيكورن_سيرفير_سيرفير_مين_لوب` | `uvicorn.server.Server.main_loop` | دالة |
| `يوفيكورن_سيرفير_سيرفير_هاندل_يكسيت` | `uvicorn.server.Server.handle_exit` | دالة |
| `يوفيكورن_لوبس_اسينسيو_اسينسيو_لوب_فاكتوري` | `uvicorn.loops.asyncio.asyncio_loop_factory` | دالة |
| `يوفيكورن_لوبس_اوتو_اوتو_لوب_فاكتوري` | `uvicorn.loops.auto.auto_loop_factory` | دالة |
| `يوفيكورن_ليفيسبان_عند_ليفيسبان_عند` | `uvicorn.lifespan.on.LifespanOn` | دالة |
| `يوفيكورن_ليفيسبان_عند_ليفيسبان_عند_ريسيف` | `uvicorn.lifespan.on.LifespanOn.receive` | دالة |
| `يوفيكورن_ليفيسبان_عند_ليفيسبان_عند_ستارتوب` | `uvicorn.lifespan.on.LifespanOn.startup` | دالة |
| `يوفيكورن_ليفيسبان_عند_ليفيسبان_عند_سيند` | `uvicorn.lifespan.on.LifespanOn.send` | دالة |
| `يوفيكورن_ليفيسبان_عند_ليفيسبان_عند_شوتدون` | `uvicorn.lifespan.on.LifespanOn.shutdown` | دالة |
| `يوفيكورن_ليفيسبان_عند_ليفيسبان_عند_مين` | `uvicorn.lifespan.on.LifespanOn.main` | دالة |
| `يوفيكورن_ليفيسبان_وف_ليفيسبان_وف` | `uvicorn.lifespan.off.LifespanOff` | دالة |
| `يوفيكورن_ليفيسبان_وف_ليفيسبان_وف_ستارتوب` | `uvicorn.lifespan.off.LifespanOff.startup` | دالة |
| `يوفيكورن_ليفيسبان_وف_ليفيسبان_وف_شوتدون` | `uvicorn.lifespan.off.LifespanOff.shutdown` | دالة |
| `يوفيكورن_ميدليوار_اسجي_2_ASGI_2_ميدليوار` | `uvicorn.middleware.asgi2.ASGI2Middleware` | دالة |
| `يوفيكورن_ميدليوار_بروكسي_هيديرس_بروكسي_هيديرس_ميدليوار` | `uvicorn.middleware.proxy_headers.ProxyHeadersMiddleware` | دالة |
| `يوفيكورن_ميدليوار_ميساج_لوجير_ميساج_لوجير_ميدليوار` | `uvicorn.middleware.message_logger.MessageLoggerMiddleware` | دالة |
| `يوفيكورن_ميدليوار_ميساج_لوجير_ميساج_ويث_بلاسيهولديرس` | `uvicorn.middleware.message_logger.message_with_placeholders` | دالة |
| `يوفيكورن_ميدليوار_وسجي_WSGI_ريسبوندير` | `uvicorn.middleware.wsgi.WSGIResponder` | دالة |
| `يوفيكورن_ميدليوار_وسجي_WSGI_ريسبوندير_بدء_ريسبونس` | `uvicorn.middleware.wsgi.WSGIResponder.start_response` | دالة |
| `يوفيكورن_ميدليوار_وسجي_WSGI_ريسبوندير_سيندير` | `uvicorn.middleware.wsgi.WSGIResponder.sender` | دالة |
| `يوفيكورن_ميدليوار_وسجي_WSGI_ريسبوندير_وسجي` | `uvicorn.middleware.wsgi.WSGIResponder.wsgi` | دالة |
| `يوفيكورن_ميدليوار_وسجي_بويلد_ينفيرون` | `uvicorn.middleware.wsgi.build_environ` | دالة |
| `يوفيكورن_يمبورتير_يمبورت_فروم_نص` | `uvicorn.importer.import_from_string` | دالة |
| `يوفيكورن_يمبورتير_يمبورت_فروم_نص_خطأ` | `uvicorn.importer.ImportFromStringError` | دالة |
| `يوفيكورن_إعداد_SSL_بروتوكول_فيرسيون` | `uvicorn.config.SSL_PROTOCOL_VERSION` | ثابت |
| `يوفيكورن_إعداد_TRACE_LOG_LEVEL` | `uvicorn.config.TRACE_LOG_LEVEL` | ثابت |
| `يوفيكورن_بروتوكولس_هتب_فلو_كونترول_HIGH_WATER_LIMIT` | `uvicorn.protocols.http.flow_control.HIGH_WATER_LIMIT` | ثابت |
| `يوفيكورن_بروتوكولس_هتب_ه_11_يمبل_HIGH_WATER_LIMIT` | `uvicorn.protocols.http.h11_impl.HIGH_WATER_LIMIT` | ثابت |
| `يوفيكورن_بروتوكولس_هتب_ه_11_يمبل_TRACE_LOG_LEVEL` | `uvicorn.protocols.http.h11_impl.TRACE_LOG_LEVEL` | ثابت |
| `يوفيكورن_بروتوكولس_هتب_ه_11_يمبل_افتراضي_MAX_ينكومبليت_EVENT_SIZE` | `uvicorn.protocols.http.h11_impl.DEFAULT_MAX_INCOMPLETE_EVENT_SIZE` | ثابت |
| `يوفيكورن_بروتوكولس_هتب_هتبتولس_يمبل_HIGH_WATER_LIMIT` | `uvicorn.protocols.http.httptools_impl.HIGH_WATER_LIMIT` | ثابت |
| `يوفيكورن_بروتوكولس_هتب_هتبتولس_يمبل_TRACE_LOG_LEVEL` | `uvicorn.protocols.http.httptools_impl.TRACE_LOG_LEVEL` | ثابت |
| `يوفيكورن_بروتوكولس_ويبسوكيتس_وسبروتو_يمبل_TRACE_LOG_LEVEL` | `uvicorn.protocols.websockets.wsproto_impl.TRACE_LOG_LEVEL` | ثابت |
| `يوفيكورن_بروتوكولس_ويبسوكيتس_ويبسوكيتس_سانسيو_يمبل_TRACE_LOG_LEVEL` | `uvicorn.protocols.websockets.websockets_sansio_impl.TRACE_LOG_LEVEL` | ثابت |
| `يوفيكورن_بروتوكولس_ويبسوكيتس_ويبسوكيتس_يمبل_TRACE_LOG_LEVEL` | `uvicorn.protocols.websockets.websockets_impl.TRACE_LOG_LEVEL` | ثابت |
| `يوفيكورن_تسجيل_TRACE_LOG_LEVEL` | `uvicorn.logging.TRACE_LOG_LEVEL` | ثابت |
| `يوفيكورن_سوبيرفيسورس_TYPE_تشيكينج` | `uvicorn.supervisors.TYPE_CHECKING` | ثابت |
| `يوفيكورن_سيرفير_TYPE_تشيكينج` | `uvicorn.server.TYPE_CHECKING` | ثابت |
| `يوفيكورن_ليفيسبان_عند_STATE_ترانسيتيون_ERROR` | `uvicorn.lifespan.on.STATE_TRANSITION_ERROR` | ثابت |
| `يوفيكورن_ميدليوار_ميساج_لوجير_TRACE_LOG_LEVEL` | `uvicorn.middleware.message_logger.TRACE_LOG_LEVEL` | ثابت |

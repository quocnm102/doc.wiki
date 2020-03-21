Qui trình phát triển một api trong một team thường gồm những bước: lấy requirment -> lên đưa ra solution -> thiết kế api -> hiện thực api -> deploy -> viết document. Vấn đề đặt ra ở đây là thời gian thiết kế api rất nhanh so với cả quá trình, chính vì thế chúng ta rất dễ bỏ sót nó trong quá trình maintain. Nếu requirment cần chỉnh sửa một api trong hàng chục thậm chí hàng trăm api, bạn hiện thực nhưng quên update lại vào document thì sẽ gây ra mâu thuẫn cho front end và product team. Giải pháp ở đây là chúng ta nên đơn giãn và đồng bộ một số bước ở quá trình ogats triển api.

Swagger sinh ra để giải quyết vấn đề này. Không chỉ hổ trợ thiết kế api và document mà nó còn làm luôn một phần trong quá trình develop (sẽ nói đến trong phần khác). Chúng ta chỉ cần thiết kế api và những phần còn lại sẽ được tự động hóa một phần hoặc tất cả (write less do more).

Những điều mà swagger đang hỗ trợ:
* API design
* API development
* API document
* API testing
* API Mocking and Virtualization
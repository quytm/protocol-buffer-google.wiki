# Mở đầu

- Để tạo ứng dụng có các đối tượng được định nghĩa bởi Protocol Buffer (PB), ta phải định nghĩa chúng trong file *.proto
- File *.proto sẽ khai báo các Message và các trường có trong Message, ngoài ra nó còn khai báo thêm một số tùy chọn khác.
- Ví dụ:
```
package tutorial;

option java_package = "com.example.tutorial";
option java_outer_classname = "AddressBookProtos";

message Person {
  required string name = 1;
  required int32 id = 2;
  optional string email = 3;

  enum PhoneType {
    MOBILE = 0;
    HOME = 1;
    WORK = 2;
  }

  message PhoneNumber {
    required string number = 1;
    optional PhoneType type = 2 [default = HOME];
  }

  repeated PhoneNumber phone = 4;
}

message AddressBook {
  repeated Person person = 1;
}
```

# Các tùy chọn

- `java_outer_classname`: là tên của file `.java` được generate ra sau khi chạy file `.proto`, file java này cung cấp các API để sử dụng các đối tượng trong nó.
- `java_package`: khai báo tên package chứa file `.java` ở trên.
- `option optimize_for = CODE_SIZE`: message chỉ override các method quan trọng, cần thiết của GeneratedMessage thay vì override toàn bộ từ đó.
- `option optimize_for = LITE_RUNTIME`: message chỉ impliment MessageLite thay vì Message.

# Message
...












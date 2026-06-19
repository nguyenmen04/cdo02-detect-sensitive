# Lab Evidence: Detect Sensitive Data in Amazon S3 buckets using Amazon Macie

## Step 1: Create an S3 Bucket and Upload Sample Data
**CLI Command:**
```powershell
# Tạo S3 Bucket (Thay thế số đuôi nếu bị trùng tên)
$BUCKET_NAME="macie-lab-bucket-nguyen-men-$(Get-Random -Minimum 100 -Maximum 999)"
aws s3 mb s3://$BUCKET_NAME --region ap-southeast-1

# Tạo file chứa dữ liệu nhạy cảm mẫu
@"
Name, Email, CreditCard
John Doe, john@example.com, 4111-1111-1111-1111
Jane Smith, jane@example.com, 5555-5555-5555-5555
"@ | Out-File -FilePath sample_sensitive_data.csv -Encoding utf8

# Upload file lên S3 Bucket
aws s3 cp sample_sensitive_data.csv s3://$BUCKET_NAME/
```

> 📸 **YÊU CẦU CHỤP ẢNH (1):** Mở [AWS Console - S3](https://s3.console.aws.amazon.com/s3/home), tìm bucket bạn vừa tạo và chụp ảnh màn hình cho thấy file `sample_sensitive_data.csv` đã được upload thành công. Chèn ảnh vào bên dưới:

*(Chèn ảnh 1 vào đây)*

---

## Step 2: Create SNS Topic and Subscribe Email
**CLI Command:**
```powershell
# Tạo SNS Topic
$TOPIC_ARN = (aws sns create-topic --name MacieAlertsTopic --query 'TopicArn' --output text)

# Đăng ký email nhận cảnh báo (Thay YOUR_EMAIL@gmail.com bằng email thật của bạn)
aws sns subscribe --topic-arn $TOPIC_ARN --protocol email --notification-endpoint YOUR_EMAIL@gmail.com

# Ghi Topic ARN ra màn hình để dùng cho bước sau
Write-Host "Topic ARN của bạn là: $TOPIC_ARN"
```
*Lưu ý: Bạn cần mở email và bấm vào link **Confirm subscription**.*

> 📸 **YÊU CẦU CHỤP ẢNH (2):** Chụp ảnh màn hình hộp thư email của bạn hiển thị thông báo "Subscription confirmed!" từ AWS. Chèn ảnh vào bên dưới:

*(Chèn ảnh 2 vào đây)*

---

## Step 3: Configure EventBridge Rule
**CLI Command:**
```powershell
# Cấp quyền cho EventBridge được gửi message vào SNS Topic
aws sns set-topic-attributes --topic-arn $TOPIC_ARN --attribute-name Policy --attribute-value "{`"Version`":`"2012-10-17`",`"Statement`":[{`"Effect`":`"Allow`",`"Principal`":{`"Service`":`"events.amazonaws.com`"},`"Action`":`"sns:Publish`",`"Resource`":`"$TOPIC_ARN`"}]}"

# Tạo EventBridge Rule lắng nghe sự kiện từ Macie
aws events put-rule --name "MacieAlertRule" --event-pattern "{ `"source`": [`"aws.macie`"], `"detail-type`": [`"Macie Finding`"] }"

# Gắn SNS Topic làm Target cho Rule
aws events put-targets --rule "MacieAlertRule" --targets "Id=`"1`",Arn=`"$TOPIC_ARN`""
```

> 📸 **YÊU CẦU CHỤP ẢNH (3):** Mở [AWS Console - EventBridge Rules](https://console.aws.amazon.com/events/home#/rules), chọn Rule `MacieAlertRule`, chuyển sang tab **Targets** và chụp ảnh màn hình cho thấy SNS Topic đã được cấu hình thành công làm target. Chèn ảnh vào bên dưới:

*(Chèn ảnh 3 vào đây)*

---

## Step 4: Enable Amazon Macie and Create Discovery Job
**CLI Command:**
```powershell
# Kích hoạt Amazon Macie (nếu báo lỗi "Macie has already been enabled", bạn có thể bỏ qua)
aws macie2 enable-macie --status ENABLED

# Lấy Account ID
$ACCOUNT_ID = (aws sts get-caller-identity --query Account --output text)

# Tạo Macie Job để scan bucket
aws macie2 create-classification-job `
    --job-type ONE_TIME `
    --name "Scan-Sensitive-Data-Job" `
    --s3-job-definition "{`"bucketDefinitions`":[{`"accountId`":`"$ACCOUNT_ID`", `"buckets`":[`"$BUCKET_NAME`"]}]}"
```

> 📸 **YÊU CẦU CHỤP ẢNH (4):** Mở [AWS Console - Macie Jobs](https://console.aws.amazon.com/macie/home#jobs), chụp ảnh màn hình cho thấy Job `Scan-Sensitive-Data-Job` đã được tạo và đang ở trạng thái `RUNNING` hoặc `COMPLETE`. Chèn ảnh vào bên dưới:

*(Chèn ảnh 4 vào đây)*

---

## Step 5: Verification (Findings & Email Alert)
Khi Job hoàn thành, Macie sẽ phát hiện thẻ tín dụng trong file và tạo một Finding. Finding này sẽ tự động kích hoạt EventBridge gửi email cho bạn thông qua SNS.

> 📸 **YÊU CẦU CHỤP ẢNH (5):** Mở [AWS Console - Macie Findings](https://console.aws.amazon.com/macie/home#findings), chụp ảnh màn hình chi tiết Finding cảnh báo về việc tìm thấy dữ liệu nhạy cảm (Credit Card). Chèn ảnh vào bên dưới:

*(Chèn ảnh 5 vào đây)*

> 📸 **YÊU CẦU CHỤP ẢNH (6):** Chụp ảnh màn hình email cảnh báo dạng JSON mà bạn nhận được từ AWS Notifications liên quan đến Macie Finding. Chèn ảnh vào bên dưới:

*(Chèn ảnh 6 vào đây)*

---
**Chúc mừng bạn đã hoàn thành bài Lab!**

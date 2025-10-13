# Cấu trúc RESTful API trong Laravel
<html>
<body>
<!--StartFragment--><h3>1. Khái niệm và Mục tiêu của API RESTful</h3><p></p><p>RESTful API (Representational State Transfer) là kiến trúc tiêu chuẩn để xây dựng các dịch vụ web. API RESTful trong Laravel nhằm cung cấp các <b>điểm cuối (endpoints)</b> cho ứng dụng client (ứng dụng di động, giao diện frontend JavaScript) truy cập và thao tác với dữ liệu. Phản hồi luôn là dữ liệu (thường là <b>JSON</b>), không phải giao diện HTML.</p><p>Ba thành phần chính làm việc cùng nhau để tạo nên một API RESTful hoàn chỉnh:</p><div class="horizontal-scroll-wrapper"><div class="table-block-component"><response-element class="" ng-version="0.0.0-PLACEHOLDER"><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!---->
Thành phần | Vai trò | Tệp Code Chính
-- | -- | --
Route | Định tuyến yêu cầu, ánh xạ URL và Phương thức HTTP tới Controller. | routes/api.php
Controller | Xử lý logic, gọi Model, và trả về dữ liệu JSON. | app/Http/Controllers/Api/...
Model | Đại diện cho cấu trúc dữ liệu, sử dụng Eloquent ORM để tương tác CSDL. | app/Models/...

</div><div _ngcontent-ng-c2116588436="" hide-from-message-actions="" class="table-footer hide-from-message-actions ng-star-inserted"><button _ngcontent-ng-c2116588436="" mat-button="" class="mdc-button mat-mdc-button-base export-sheets-button-container mat-mdc-button mat-unthemed ng-star-inserted" mat-ripple-loader-uninitialized="" mat-ripple-loader-class-name="mat-mdc-button-ripple" jslog="184701;track:generic_click,impression;BardVeMetadataKey:[[&quot;r_7e181fdd2911f2ac&quot;,&quot;c_70f8cdb76ef6470c&quot;,null,null,null,null,null,null,1,null,null,null,0]]"><span class="mat-mdc-button-persistent-ripple mdc-button__ripple"></span><span class="mdc-button__label"><span _ngcontent-ng-c2116588436="" class="export-sheets-button"><span _ngcontent-ng-c2116588436="" class="export-sheets-icon"><mat-icon _ngcontent-ng-c2116588436="" role="img" fonticon="drive_spreadsheet" class="mat-icon notranslate google-symbols mat-ligature-font mat-icon-no-color" aria-hidden="true" data-mat-icon-type="font" data-mat-icon-name="drive_spreadsheet"></mat-icon></span><span _ngcontent-ng-c2116588436="">Xuất sang Trang tính</span></span></span><span class="mat-focus-indicator"></span><span class="mat-mdc-button-touch-target"></span></button><!----><!----></div><!----></div><!----></table-block><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----></response-element></div></div><hr><p></p><h3>3. Xây dựng Controller API (SongController)</h3><p></p><p>Controller API thực hiện logic, sử dụng <b>Model</b> để thao tác với CSDL, và trả về phản hồi JSON.</p><p><b>Ví dụ Phương thức <code>index</code> và <code>store</code> trong SongController:</b></p><response-element class="" ng-version="0.0.0-PLACEHOLDER"><!----><!----><!----><!----><code-block _nghost-ng-c587068631="" class="ng-tns-c587068631-183 ng-star-inserted" style=""><!----><!----><div _ngcontent-ng-c587068631="" class="code-block ng-tns-c587068631-183 ng-animate-disabled ng-trigger ng-trigger-codeBlockRevealAnimation" jslog="223238;track:impression,attention;BardVeMetadataKey:[[&quot;r_7e181fdd2911f2ac&quot;,&quot;c_70f8cdb76ef6470c&quot;,null,&quot;rc_184e3291dece1e19&quot;,null,null,&quot;vi&quot;,null,1,null,null,1,0]]" style="display: block;" data-hveid="0" decode-data-ved="1" data-ved="0CAAQhtANahgKEwjxkfGQj6GQAxUAAAAAHQAAAAAQpAI"><div _ngcontent-ng-c587068631="" class="code-block-decoration header-formatted gds-title-s ng-tns-c587068631-183 ng-star-inserted" style=""><span _ngcontent-ng-c587068631="" class="ng-tns-c587068631-183">PHP</span><div _ngcontent-ng-c587068631="" class="buttons ng-tns-c587068631-183 ng-star-inserted"><button _ngcontent-ng-c587068631="" aria-label="Sao chép mã" mat-icon-button="" mattooltip="Sao chép mã" class="mdc-icon-button mat-mdc-icon-button mat-mdc-button-base mat-mdc-tooltip-trigger copy-button ng-tns-c587068631-183 mat-unthemed ng-star-inserted" mat-ripple-loader-uninitialized="" mat-ripple-loader-class-name="mat-mdc-button-ripple" mat-ripple-loader-centered="" jslog="179062;track:generic_click,impression;BardVeMetadataKey:[[&quot;r_7e181fdd2911f2ac&quot;,&quot;c_70f8cdb76ef6470c&quot;,null,&quot;rc_184e3291dece1e19&quot;,null,null,&quot;vi&quot;,null,1,null,null,1,0]];mutable:true"><span class="mat-mdc-button-persistent-ripple mdc-icon-button__ripple"></span><mat-icon _ngcontent-ng-c587068631="" role="img" fonticon="content_copy" class="mat-icon notranslate google-symbols mat-ligature-font mat-icon-no-color" aria-hidden="true" data-mat-icon-type="font" data-mat-icon-name="content_copy"></mat-icon><span class="mat-focus-indicator"></span><span class="mat-mdc-button-touch-target"></span></button><!----><!----></div><!----></div><!----><div _ngcontent-ng-c587068631="" class="formatted-code-block-internal-container ng-tns-c587068631-183"><div _ngcontent-ng-c587068631="" class="animated-opacity ng-tns-c587068631-183"><pre _ngcontent-ng-c587068631="" class="ng-tns-c587068631-183"><code _ngcontent-ng-c587068631="" role="text" data-test-id="code-content" class="code-container formatted ng-tns-c587068631-183"><span class="hljs-comment">// app/Http/Controllers/Api/SongController.php</span>

<span class="hljs-keyword">use</span> <span class="hljs-title">App</span>\<span class="hljs-title">Models</span>\<span class="hljs-title">Song</span>;
<span class="hljs-keyword">use</span> <span class="hljs-title">Illuminate</span>\<span class="hljs-title">Http</span>\<span class="hljs-title">Request</span>;
<span class="hljs-keyword">use</span> <span class="hljs-title">App</span>\<span class="hljs-title">Http</span>\<span class="hljs-title">Controllers</span>\<span class="hljs-title">Controller</span>; <span class="hljs-comment">// Nên extends từ base Controller</span>

<span class="hljs-class"><span class="hljs-keyword">class</span> <span class="hljs-title">SongController</span> <span class="hljs-keyword">extends</span> <span class="hljs-title">Controller</span>
</span>{
    <span class="hljs-comment">/**
     * Lấy danh sách tất cả bài hát.
     */</span>
    <span class="hljs-keyword">public</span> <span class="hljs-function"><span class="hljs-keyword">function</span> <span class="hljs-title">index</span>(<span class="hljs-params"></span>)
    </span>{
        <span class="hljs-comment">// Sử dụng Model (Eloquent ORM) để lấy dữ liệu</span>
        <span class="hljs-variable">$songs</span> = Song::with(<span class="hljs-string">'artist'</span>)-&gt;paginate(<span class="hljs-number">15</span>); 
        
        <span class="hljs-comment">// Trả về dữ liệu dưới dạng JSON</span>
        <span class="hljs-keyword">return</span> response()-&gt;json(<span class="hljs-variable">$songs</span>, <span class="hljs-number">200</span>); 
    }

    <span class="hljs-comment">/**
     * Xử lý tạo bài hát mới.
     */</span>
    <span class="hljs-keyword">public</span> <span class="hljs-function"><span class="hljs-keyword">function</span> <span class="hljs-title">store</span>(<span class="hljs-params">Request <span class="hljs-variable">$request</span></span>)
    </span>{
        <span class="hljs-comment">// 1. Validate dữ liệu đầu vào</span>
        <span class="hljs-variable">$request</span>-&gt;validate([
            <span class="hljs-string">'title'</span> =&gt; <span class="hljs-string">'required|max:255'</span>,
            <span class="hljs-string">'artist_id'</span> =&gt; <span class="hljs-string">'required|exists:artists,id'</span>,
            <span class="hljs-comment">// ... các trường khác</span>
        ]);

        <span class="hljs-comment">// 2. Tương tác với Model để lưu CSDL</span>
        <span class="hljs-variable">$song</span> = Song::create(<span class="hljs-variable">$request</span>-&gt;all());

        <span class="hljs-comment">// 3. Trả về phản hồi JSON với mã 201 Created</span>
        <span class="hljs-keyword">return</span> response()-&gt;json([
            <span class="hljs-string">'message'</span> =&gt; <span class="hljs-string">'Bài hát đã được tạo thành công.'</span>,
            <span class="hljs-string">'song'</span> =&gt; <span class="hljs-variable">$song</span>
        ], <span class="hljs-number">201</span>);
    }
    
    <span class="hljs-comment">// ... các phương thức show, update, destroy</span>
}
</code></pre><!----></div></div></div><!----><!----></code-block><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----></response-element><p></p><h3>4. Vai trò của Model &amp; Migration</h3><p></p><ul><li><p><b>Migration:</b> Đảm bảo cấu trúc CSDL (bảng <code>songs</code> với các cột <code>title</code>, <code>artist_id</code>, <code>file_path</code>) được thiết lập và đồng bộ.</p></li><li><p><b>Model (Song):</b> Cung cấp các phương thức tĩnh (<code>Song::create()</code>, <code>Song::with('artist')-&gt;...</code>) cho Controller để thao tác dễ dàng với CSDL mà không cần viết SQL thô, đảm bảo tính nhất quán (ORM).</p></li></ul><p>Cấu trúc này đảm bảo tách biệt rõ ràng giữa định tuyến, logic xử lý, và lớp dữ liệu, làm cho API dễ phát triển, kiểm thử và mở rộng.</p><!--EndFragment-->
</body>
</html>
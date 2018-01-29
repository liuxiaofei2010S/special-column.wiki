1.一行超出省略

 html:

      <div>
        <p>
           <span>白日依山尽，黄河入海流</span>
        </p>
      </div>

 less:

     div {
        width: 200px; 
        height: 200px;
        background-color: #eee;
     }
     /* IE下的样式 */
     p span {
       display: block;
       width: 200px;
       overflow: hidden;
       white-space: nowrap;
       text-overflow: ellipsis;
     }

     /* FF 下的样式 */
    p {
      clear: both;
      &:after {
        content: "...";
      }
      span {
        float: left;
        max-width: 175px; /*IE不能解释该属性，而FF可以*/
      }
    }
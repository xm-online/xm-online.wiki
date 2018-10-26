# LEP - download links as CSV file function

Entity specification for the function:
```yml
...
      functions:
          - key: DOWNLOAD-LINKS
            name: { en: "Download" }
            saveFunctionContext: false
            onlyData: true
...
```

```groovy
import org.slf4j.LoggerFactory;
import org.springframework.data.jpa.domain.Specifications;
import org.springframework.web.context.request.RequestContextHolder;
import org.springframework.web.context.request.ServletRequestAttributes;
import javax.servlet.ServletOutputStream;

log = LoggerFactory.getLogger(getClass());

def xmEntity = lepContext.inArgs.functionInput.xmEntity;
def response = ((ServletRequestAttributes) RequestContextHolder.getRequestAttributes()).getResponse();

def linkService = lepContext.services.linkService;
def links = linkService.findAll(Specifications.where({ root, query, cb ->
        return cb.and(cb.equal(root.get('source').get('id'), xmEntity.id))
    }));

log.info("links {}", links);

ServletOutputStream out = response.getOutputStream();
out.write("TYPE,NAME\n".getBytes());
links.forEach({ l ->            
        out.write(("${l.typeKey},${l.target.name}\n").getBytes());
    });

response.setContentType("text/csv");
response.setHeader("Content-Disposition", "attachment; filename=\"${xmEntity.key}.csv\"");
response.flushBuffer();

out.close();

return [:]
```
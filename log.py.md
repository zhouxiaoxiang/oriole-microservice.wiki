```
from oriole_service.app import *                                                                                                                   

class LogService(App):
    name = service_name(__file__)
    ver = "1.0.0"

    @rpc
    def add(self, params={"param": "eric"}):
        self.log.debug("# %s(%s)" % ("add", params))
        # self.db.add()
        # self.db.commit()
        return self._o(params)
)
```
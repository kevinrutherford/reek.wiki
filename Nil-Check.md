Perform nil check is a type check. Which violates "tell, don't ask".

##  Current Support in Reek

The nil check reports use of 
* <code>.nil?</code> method
* <code>==</code> and <code>===</code> operators with checking vs. <code>nil</code>
* case statements use syntax like <code>when nil</code>
